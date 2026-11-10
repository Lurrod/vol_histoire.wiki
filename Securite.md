# Sécurité

## Signaler une faille

**Ne décrivez jamais une faille dans un ticket public.**

Utilisez le signalement privé de vulnérabilité de GitHub : onglet **Security** du dépôt, puis **Report a vulnerability** (lien direct : <https://github.com/Lurrod/vol_histoire/security/advisories/new>). Le signalement n'est visible que du mainteneur.

Indiquez si possible la page ou la route concernée, les étapes pour reproduire avec les requêtes envoyées, et l'impact estimé. Pendant vos tests, n'utilisez que des comptes créés par vous, ne touchez à aucune donnée d'un autre utilisateur et limitez le volume de requêtes : le site partage son serveur avec d'autres services.

La politique complète (périmètre, suivi, versions prises en charge) est dans [`SECURITY.md`](https://github.com/Lurrod/vol_histoire/blob/main/SECURITY.md). Le site publie aussi un fichier `/.well-known/security.txt`.

## Mesures en place

### Content-Security-Policy

Chaque réponse reçoit une CSP construite autour d'un **nonce aléatoire par requête** (`backend/app.js`) :

- `script-src 'nonce-…' 'strict-dynamic'` : seuls les scripts portant le nonce s'exécutent, et ils peuvent charger d'autres scripts (gestionnaire de balises après consentement, hCaptcha, Sentry local). Un `<script>` injecté dans le HTML n'a pas le nonce et reste bloqué, même s'il vise un hôte autorisé. Le serveur ne pose le nonce que sur les `<script src>` qui visent un fichier du site.
- `style-src-elem 'self' 'nonce-…'` et **`style-src-attr 'none'`** : aucun attribut `style="…"` n'est accepté ; les `<style>` doivent porter le nonce, ajouté automatiquement par le serveur aux pages qu'il sert.
- `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`, `default-src 'self'` ; images, polices et connexions limitées au site et aux quelques services nécessaires (mesure d'audience après consentement, hCaptcha).
- **Remontée des violations** : directives `report-uri` et `report-to` (avec l'en-tête `Reporting-Endpoints`) vers `POST /api/csp-report`. Les deux formats de rapport sont acceptés, ramenés à une forme courte et journalisés, sans IP ni user-agent, les URL réduites à l'origine et au chemin (une page de réinitialisation porte son jeton dans la chaîne de requête). Rien n'est stocké en base, et la route a son propre limiteur.

### En-têtes HTTP

| En-tête | Valeur |
|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | caméra, micro et géolocalisation désactivés |
| `Cross-Origin-Opener-Policy` | `same-origin` |
| `Cross-Origin-Resource-Policy` | `same-site` |

`X-Powered-By` est retiré.

### Limitation de débit

Par adresse IP, sur des fenêtres de 15 minutes, avec Redis si disponible (compteurs partagés) et repli en mémoire sinon :

| Limiteur | Requêtes | Routes |
|---|---|---|
| Global | 200 | toute l'API |
| Inscription | 10 | `POST /register` |
| Connexion | 20 | `POST /login` |
| Rafraîchissement | 30 | `POST /refresh` |
| Jetons email | 5 | vérification d'email, confirmation de changement d'adresse, réinitialisation du mot de passe |
| Envoi d'email | 3 | renvoi de la vérification, mot de passe oublié |
| Contact | 5 | `POST /contact` |
| Export de données | 10 | `GET /users/me/export` |
| Rapports CSP | 60 | `POST /csp-report` |

S'y ajoute un **verrouillage par compte** : 10 échecs de connexion bloquent le compte 15 minutes. Le compteur est incrémenté en SQL, ce qui tient aussi face à des tentatives parallèles. hCaptcha protège l'inscription, le mot de passe oublié et le formulaire de contact.

### Mots de passe

- Hachage **bcrypt**, coût 12.
- Règles à l'inscription, au changement et à la réinitialisation : **8 à 128 caractères**, au moins une majuscule, une minuscule et un chiffre (`isValidPassword()` dans `backend/validators.js`). La connexion ne revérifie pas le format, pour rester compatible avec les comptes anciens.
- La comparaison bcrypt est exécutée même pour une adresse inconnue (empreinte factice) : le temps de réponse ne révèle pas l'existence d'un compte. Échec, compte inconnu et compte verrouillé reçoivent le même message.
- Le mot de passe actif est choisi **au moment de la vérification de l'email** : une pré-inscription faite par un tiers avec votre adresse n'active pas son mot de passe.

### Jetons envoyés par email

- Vérification d'email (30 minutes), réinitialisation du mot de passe (15 minutes), changement d'adresse (30 minutes).
- **Stockés hachés** (SHA-256) dans `email_tokens.token_hash` : une fuite de la table ou d'une sauvegarde ne permet ni de réinitialiser un mot de passe ni de confirmer un changement d'adresse.
- **Usage unique** : la consommation est un `UPDATE … WHERE used_at IS NULL … RETURNING`, atomique.
- Changer d'adresse ou de mot de passe exige le mot de passe actuel. Le changement d'adresse est confirmé par un lien envoyé à la nouvelle adresse, et l'ancienne est prévenue.

### Sessions

- Jeton d'accès JWT de **15 minutes**, algorithme fixé (`HS256`, tout autre algorithme est refusé), conservé en mémoire côté navigateur et envoyé en `Authorization: Bearer`.
- Il porte la version du compte (`token_version`), relue en base à chaque requête avec le rôle : rétrogradation, suppression, changement d'email ou de mot de passe invalident immédiatement les jetons émis.
- Refresh token de **7 jours**, en cookie `HttpOnly`, `SameSite=Strict`, `Path=/api`, `Secure` en production. Son identifiant (`jti`) est enregistré en base.
- **Rotation à chaque rafraîchissement, avec détection de rejeu** : présenter un refresh token déjà remplacé révoque toutes les sessions du compte (`REFRESH_REPLAY`). Les jetons révoqués sont conservés jusqu'à leur expiration pour pouvoir détecter ce rejeu.
- **CSRF** : pas de jeton dédié. La combinaison cookie `SameSite=Strict`, jeton d'accès en en-tête, CORS restreint à `ALLOWED_ORIGINS` et `form-action 'self'` couvre ce risque.

### Entrées et sorties

- **SQL** : requêtes paramétrées exclusivement, tri sur liste blanche, filtres (`type`, `war`, `mission`, `generation`) validés contre le référentiel.
- **Validation** à la frontière : `backend/validators.js` (email, mot de passe, URL, données d'appareil), identifiants numériques bornés, recherche nettoyée et limitée à 100 caractères, octet NUL rejeté en 400, corps JSON limité à 100 Ko.
- **Rendu** : `escapeHtml()` avant toute insertion dans le DOM (guillemets compris, donc sûr dans un attribut), DOMPurify pour le HTML (`safeSetHTML()`), y compris en sortie du parseur Markdown des récits.
- **Erreurs** : le gestionnaire global renvoie un message générique et un identifiant d'erreur ; les journaux masquent les données personnelles.
- **Fichiers statiques** : `node_modules`, tests, couverture et manifestes npm du dossier `frontend/` ne sont jamais servis.

### Chaîne d'approvisionnement

- `npm audit` bloquant en CI (seuil `high` pour les dépendances de production et le frontend).
- Actions GitHub épinglées par SHA de commit ; Dependabot tient à jour actions et dépendances.
- Aucun secret dans le dépôt : tout passe par `backend/.env`, non versionné ; `backend/.env.example` ne contient que des valeurs factices.

### Limites connues

- Pas d'authentification à deux facteurs.
- La version de production est la seule à recevoir des correctifs.
