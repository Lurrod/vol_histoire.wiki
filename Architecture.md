# Architecture

Vol d'Histoire est une application monolithique : un seul processus Node.js sert à la fois l'API JSON, les pages HTML et les fichiers statiques. Il n'y a ni framework front, ni ORM, ni étape de build côté serveur.

## Stack

| Couche | Technologies |
|---|---|
| Frontend | HTML5, CSS3 (custom properties, cascade `@layer`, mobile-first), JavaScript ES2015+ natif |
| Bundling | esbuild (`scripts/build-js.js`), minifieur CSS maison (`scripts/build-css.js`) |
| Backend | Node.js 24, Express 5, CommonJS |
| Base de données | PostgreSQL via `pg` (requêtes paramétrées), recherche plein texte `tsvector` + index GIN |
| Cache | Redis facultatif, repli en mémoire |
| Authentification | JWT d'accès + refresh token en cookie, bcryptjs |
| Email | Nodemailer |
| Tests | Jest, Supertest, Playwright, autocannon |
| Documentation API | OpenAPI 3 (`backend/openapi.yaml`) et Swagger UI hors production |

## Arborescence commentée

```
backend/
├── server.js             Démarrage : contrôle des variables obligatoires, pool PostgreSQL, Redis, écoute
├── app.js                Application Express : en-têtes, CSP, CORS, limiteurs, statiques, montage des routes
├── db.js                 Aide transactionnelle (withTransaction)
├── logger.js             Journaux JSON, masquage des données personnelles, Sentry facultatif
├── mailer.js             Envoi des emails (vérification, réinitialisation, contact)
├── i18n.js               Résolution de la langue (req.lang) et sélection des champs _en
├── validators.js         Validation pure des entrées (email, mot de passe, données d'appareil)
├── openapi.yaml          Spécification de l'API
├── middleware/           auth (JWT, rôles, cookies), asyncHandler, hcaptcha, csp-report,
│                         input-guards, observability, sanitize-logs, serveHtml
├── routes/               Un routeur par domaine : airplanes, auth, users, favorites, facets,
│                         wars, credits, stats, timeline, hero, contact, monitoring, sitemap,
│                         details-ssr, conflicts-ssr
├── repositories/         Tout le SQL, par domaine (le pool est passé en paramètre)
├── utils/                airplane-fields (table unique des champs d'un appareil), cache,
│                         search, ssr-head, url, day, static-guard, network
├── migrations/           Migrations rejouables pour les bases déjà installées
├── db_backup/            db.sql (schéma + référentiel), 434 fiches, frise, relations
└── __tests__/            Jest : base simulée, intégration PostgreSQL, charge

frontend/
├── *.html                Pages (accueil, hangar, fiche, conflits, frise, favoris, réglages,
│                         connexion, contact, pages légales, crédits, hors ligne, 404…)
├── partials/             header.html et footer.html, inclus par le serveur
├── css/                  Sources + bundles *.min.css générés
├── js/                   Un point d'entrée par page + modules par page (hangar/, details/,
│                         home/, timeline/, favorites/, settings/, login/) + shared/
│   ├── dist/             Bundles générés par esbuild
│   └── vendor/           DOMPurify et Sentry, copiés depuis frontend/node_modules au build
├── locales/              fr.json, en.json
├── assets/               Photos des appareils (JPG + WebP + AVIF, vignettes), drapeaux, carte
└── sw.js                 Service worker

e2e/                      Playwright : specs, aides, scripts de seed
scripts/                  build-js, build-css, build-icons, build-map, build-favicons,
                          build-pwa-icons, convert-images, optimize-jpg, rollback.sh
```

## Chemin d'une requête

1. **Compression**, puis génération d'un **nonce CSP** propre à la requête.
2. **En-têtes de sécurité** : Content-Security-Policy, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, COOP/CORP, `Reporting-Endpoints` (voir [[Sécurité|Securite]]).
3. **CORS** limité aux origines de `ALLOWED_ORIGINS` (une origine refusée reçoit un 403), lecture du JSON (100 Ko au plus) et des cookies.
4. **Observabilité** : identifiant de requête, journal d'accès, métriques.
5. **Sur `/api/`** : limiteur de débit global, rejet des octets NUL, collecte des rapports CSP.
6. **Langue** : `langMiddleware` pose `req.lang` (`?lang=` d'abord, puis `Accept-Language`, français par défaut). Il est monté pour toutes les requêtes, pas seulement l'API, afin que les rendus serveur soient dans la langue du visiteur.
7. **Redirections 301** des variantes d'URL de page (`/hangar.html`, `/HANGAR`, `/hangar/` vers `/hangar`), puis fichiers statiques.
8. **Rendu serveur** des fiches et des conflits, pages HTML, puis **routes `/api`**.
9. Chaque routeur valide ses entrées, contrôle l'authentification et le rôle si besoin (`authorize([...])`), puis appelle un **repository** qui exécute le SQL paramétré sur **PostgreSQL**.
10. Un **gestionnaire d'erreurs global** renvoie des codes propres (400, 413, 415 pour les corps invalides) et un 500 générique avec un identifiant d'erreur, sans détail interne.

Les routeurs sont des fabriques (`createAirplanesRouter(() => pool)`) : le pool est injecté par `app.setPool(pool)`, ce qui permet aux tests de le remplacer par une base simulée.

## Pages HTML : `serveHtml` et partials

Au démarrage, `middleware/serveHtml.js` lit tous les `frontend/*.html` et les garde en mémoire après trois transformations :

1. chaque marqueur `<!-- @include header -->` ou `<!-- @include footer -->` est remplacé par le fragment de `frontend/partials/`, avec le lien de navigation actif calculé d'après la page ;
2. chaque référence à `css/` ou `js/` reçoit un paramètre `?v=<version>`, ce qui autorise un cache navigateur d'un an sans risque de servir un ancien fichier ;
3. une variante anglaise est préparée (attribut `lang`, titre, description, Open Graph, canonical).

À chaque réponse, le nonce de la requête est ajouté sur les `<style>` et les `<script src>` locaux.

Conséquences pratiques :

- une page n'est complète que **servie par le backend** ; ouverte par un serveur statique, elle n'a ni en-tête ni pied de page ;
- toute modification d'un fichier HTML demande un **redémarrage du backend**, le cache étant construit au démarrage.

## Rendu serveur des fiches et des conflits

- `routes/details-ssr.js` sert `/details/<slug>-<id>`. L'ancienne forme `/details?id=<id>` et tout slug inexact sont redirigés en 301 vers l'URL canonique. Le serveur réécrit le titre, la description, les balises Open Graph, le canonical, les `hreflang` et le JSON-LD de la fiche.
- `routes/conflicts-ssr.js` sert `/conflits` et `/conflits/<slug>` ; un slug inconnu renvoie 404.
- **Langue** : la version française est l'URL nue (également `x-default`), la version anglaise est la même URL suivie de `?lang=en`. Chaque version porte un canonical vers elle-même, et les liens `hreflang` fr / en / x-default sont réciproques (`utils/ssr-head.js`).

Le reste du contenu est rendu côté client à partir de l'API.

## Frontend

- **Un point d'entrée court par page** (`hangar.js`, `details.js`, `timeline.js`…) orchestre des modules rangés par page sous l'espace de noms `VH.<page>`. Les modules partagés vivent dans `js/shared/` (carte d'appareil, comparateur, image `<picture>`, formulaire d'appareil) et à la racine de `js/` (`auth.js`, `i18n.js`, `cookies.js`, `nav.js`, `utils.js`).
- **Bundles JS** : `scripts/build-js.js` concatène et minifie un cœur commun (`app.min.js`) et un bundle par page dans `frontend/js/dist/`. Il génère aussi `js/app-version.js` (version du `package.json` racine), `js/shared/airplane-fields.js` (dérivé de `backend/utils/airplane-fields.js`, source unique des champs du formulaire d'appareil) et `js/vendor/`.
- **Bundles CSS** : `scripts/build-css.js` produit `core.min.css` et un `<page>.min.css` par page. La cascade est ordonnée par `@layer guards, base, components, shared, page, utilities` : une feuille de page surcharge le commun sans course à la spécificité.
- **Icônes** : un sous-ensemble de Font Awesome converti en SVG par `scripts/build-icons.py` (`js/icons.js`). Le script remplace chaque `<i class="fa-x">` par `<svg class="icon icon-x">` ; les règles CSS s'écrivent donc sur `.icon` / `.icon-x`.
- **Service worker** (`frontend/sw.js`) : pré-cache du squelette, navigation en réseau d'abord avec repli hors ligne, CSS/JS versionnés en cache d'abord, photos en *stale-while-revalidate* dans un cache plafonné. Il n'intercepte jamais `/api/*`. La version vient de l'URL d'enregistrement ; la constante `CACHE_VERSION` sert de repli et se met à jour à chaque release.
- **i18n** : `frontend/locales/fr.json` et `en.json` côté client, `backend/i18n.js` côté serveur. En base, chaque champ traduisible a son jumeau `_en`.

## Cache : Redis ou mémoire

Si `REDIS_URL` est défini, `app.initRedis()` branche Redis pour deux usages : les compteurs des limiteurs de débit (partagés entre instances) et le cache applicatif `utils/cache.js` (éphéméride de l'accueil, frise, sitemap). Les statistiques globales ont leur propre cache en mémoire de cinq minutes. Si Redis est absent ou tombe en cours de route, tout retombe en mémoire, sans erreur : le site fonctionne, le cache n'est simplement plus partagé.
