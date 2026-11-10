# API

L'API REST est servie sous `/api` par le même processus que le site. Elle répond en JSON.

- **Spécification de référence** : [`backend/openapi.yaml`](https://github.com/Lurrod/vol_histoire/blob/main/backend/openapi.yaml) (OpenAPI 3). Cette page n'en donne qu'une vue d'ensemble.
- **Swagger UI** : `http://localhost:3000/api/docs` sur une instance de développement. La documentation interactive est désactivée en production (404).

## Langue

Les réponses traduisibles suivent `req.lang` : paramètre `?lang=fr|en`, sinon en-tête `Accept-Language`, sinon français. Les filtres, eux, utilisent toujours les **noms français canoniques** (`country=France`, `war=Guerre de Corée`) ; les réponses exposent ces valeurs stables dans des champs dédiés (`country_name_fr`, `type_name_fr`, `name_fr` selon les routes), à utiliser plutôt que les libellés traduits.

## Authentification

Le schéma combine un jeton d'accès court en mémoire et un refresh token en cookie :

1. `POST /api/login` avec `{ email, password }` renvoie `{ token }` (JWT d'accès, **15 minutes**) et pose deux cookies :
   - `refreshToken` : `HttpOnly`, `SameSite=Strict`, `Path=/api`, `Secure` en production, valable **7 jours** ;
   - `vh_session` : témoin sans contenu sensible, lisible par le script, qui indique seulement qu'une session peut être rafraîchie.
2. Les routes protégées attendent l'en-tête :

   ```
   Authorization: Bearer <token>
   ```

3. `POST /api/refresh` (cookie envoyé automatiquement) renvoie un nouveau `{ token }` et **remplace** le refresh token (rotation). Présenter un refresh token déjà remplacé est traité comme un vol : toutes les sessions du compte sont révoquées et la réponse est `401` avec `code: "REFRESH_REPLAY"`.
4. `POST /api/logout` révoque le refresh token et efface les cookies.

Le jeton d'accès porte la version du compte (`token_version`), comparée en base à chaque requête : un changement de rôle, d'email ou de mot de passe, ou la suppression du compte, invalide immédiatement les jetons déjà émis.

**Rôles** : `1` administrateur, `2` éditeur, `3` utilisateur. La création, la modification et la suppression d'appareils exigent le rôle 1 ou 2 ; la gestion des utilisateurs, le rôle 1.

Les requêtes d'écriture depuis un navigateur doivent provenir d'une origine listée dans `ALLOWED_ORIGINS`.

## Groupes d'endpoints

| Groupe | Routes principales | Accès |
|---|---|---|
| Authentification | `POST /register`, `/login`, `/refresh`, `/logout`, `/auth/verify-email`, `/auth/resend-verification`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/confirm-email-change` | public (limité en débit, hCaptcha sur inscription et mot de passe oublié) |
| Utilisateurs | `GET /users` (admin), `GET/PUT/DELETE /users/{id}`, `GET /users/me/export` (export RGPD), `PUT /admin/users/{id}` | connecté ; admin pour la gestion |
| Appareils | `GET /airplanes`, `GET /airplanes/{id}`, `POST /airplanes`, `PUT/DELETE /airplanes/{id}` | lecture publique, écriture admin/éditeur |
| Données liées | `GET /airplanes/{id}/armament`, `/tech`, `/missions`, `/wars`, `/related` (tout en un), `/lineage` (filiation) | public |
| Facettes | `GET /airplanes/facets` : compteurs par valeur de filtre pour le hangar | public |
| Référentiels | `GET /countries`, `/nations`, `/generations`, `/types`, `/manufacturers`, `/wars`, `/wars/{slug}`, `/referentials` (tout en une requête), `/credits` (crédits photo) | public |
| Favoris | `GET /favorites`, `POST/DELETE /favorites/{airplaneId}`, `GET /airplanes/{id}/favorite` | connecté |
| Contenus | `GET /stats`, `GET /hero/discoveries` (éphéméride et appareil du jour), `GET /timeline` (frise) | public |
| Contact | `POST /contact` | public (hCaptcha, limité en débit) |
| Service | `GET /config` (version, clé de site hCaptcha), `GET /health`, `GET /live`, `GET /ready`, `GET /metrics` et `GET /status` (jeton dédié), `POST /csp-report` | public, sauf métriques et statut |

Hors `/api`, le serveur expose aussi `/sitemap.xml`, les fiches en rendu serveur (`/details/<slug>-<id>`) et les pages de conflit (`/conflits/<slug>`).

## Liste des appareils : `GET /api/airplanes`

| Paramètre | Effet |
|---|---|
| `page` | Numéro de page, à partir de 1. |
| `limit` | Taille de page, de 1 à **100** (100 par défaut, plafonné au-delà). Le hangar demande 6 résultats par page. |
| `sort` | `default`, `alphabetical`, `nation`, `service-date`, `generation`, `type`. Ignoré quand `search` est présent. |
| `country` | Nom français canonique du pays de conception (`France`, `États-Unis`). |
| `generation` | Entier ; 400 si la génération n'existe pas. |
| `type` | Nom français du type (`Chasseur`) ; 400 si inconnu. |
| `war` | Nom français du conflit (`Guerre du Vietnam`) ; 400 si inconnu. |
| `mission` | Nom français de la mission (`Interception`) ; 400 si inconnue. |
| `search` | Recherche plein texte (100 caractères au plus), résultats triés par pertinence. |

Réponse :

```json
{ "data": [ { "id": 30, "name": "Rafale", "country_name_fr": "France", "type_name_fr": "Multirôle" } ],
  "total": 434, "page": 1, "limit": 6 }
```

La pagination se fait par `OFFSET`. Pour retrouver un appareil précis, utilisez `search` plutôt que de parcourir les pages.

**Recherche** : la saisie est interprétée par `websearch_to_tsquery` (mots libres, `"phrase exacte"`, `-exclusion`, `or`). Sans syntaxe avancée, le dernier mot est aussi cherché comme **préfixe** : `mira` trouve « Mirage ». Dès que la saisie contient une syntaxe avancée, la variante par préfixe est abandonnée pour ne pas en changer le sens.

**Écriture** (`PUT /api/airplanes/{id}`) : un champ **absent** du corps reste inchangé ; un champ envoyé à `null` ou `''` est effacé.

**Filiation** (`GET /api/airplanes/{id}/lineage`) : chaîne complète des prédécesseurs et successeurs, au plus six maillons de chaque côté. `depth` vaut 0 pour l'appareil demandé, est négatif en amont et positif en aval.

## Codes de réponse

| Code | Signification |
|---|---|
| 400 | Paramètre ou corps invalide (validation, JSON mal formé, octet NUL). Également renvoyé pour un échec de connexion, avec un message identique que le compte existe ou non. |
| 401 | Jeton d'accès expiré ou invalide, session révoquée, refresh token absent, invalide ou rejoué. Le corps porte un `code` (`TOKEN_EXPIRED`, `TOKEN_INVALID`, `TOKEN_REVOKED`, `NO_REFRESH_TOKEN`, `REFRESH_REVOKED`, `REFRESH_REPLAY`…). |
| 403 | Rôle insuffisant, requête protégée sans jeton, email non vérifié (`EMAIL_NOT_VERIFIED`), origine refusée. |
| 404 | Ressource inconnue. |
| 409 | Conflit : adresse email déjà prise par un autre compte, lors d'une modification de compte ou de la confirmation d'un changement d'adresse. L'inscription, elle, répond de la même façon que l'adresse soit libre ou non. |
| 413 | Corps de requête supérieur à 100 Ko. |
| 429 | Limite de débit atteinte (fenêtres de 15 minutes, en-têtes `RateLimit-*` standard). |
| 500 | Erreur interne : message générique et identifiant d'erreur, sans détail technique. |

Les erreurs ont la forme `{ "message": "…" }`, en français, avec parfois un champ `code`.
