# Tests et qualité

Quatre familles de tests et deux contrôles statiques, tous exécutés par l'intégration continue sur chaque pull request vers `main`.

| Suite | Outil | Volume (v4.14.1) | Commande |
|---|---|---|---|
| Backend, base simulée | Jest + Supertest | 869 tests, 18 suites | `cd backend && npm test` |
| Backend, intégration PostgreSQL | Jest + vraie base | 4 suites (`backend/__tests__/integration/`) | `IT_DATABASE_URL=… npm test` |
| Backend, charge | autocannon | 1 suite | `cd backend && npm run test:load` |
| Frontend | Jest + jsdom | 1 469 tests, 70 suites | `cd frontend && npx jest` |
| E2E | Playwright (Chromium) | 136 scénarios, 21 specs | `cd e2e && npm test` |
| Lint | ESLint | backend, frontend, scripts | `npm run lint` |
| HTML | html-validate | `frontend/*.html` | `npx --yes html-validate@11.21.0 "frontend/*.html"` |

Les volumes ont été relevés en lançant les suites (backend sans `IT_DATABASE_URL`, frontend) et, pour Playwright, avec `npx playwright test --list`.

## Backend

```bash
cd backend
npm test                 # jest --config jest.config.json --testPathIgnorePatterns=load
npm run test:coverage    # idem, avec couverture
npm run test:load        # tests de charge seuls
```

Sans base de données, `npm test` exécute 869 tests et en saute 5 : les quatre suites d'intégration s'annoncent « sautées : IT_DATABASE_URL absent ». Les tests de route remplacent le pool PostgreSQL par une base simulée (`app.setPool(mock)`) : ils vérifient le comportement HTTP, la validation et les codes de retour, mais **n'exécutent pas le SQL**.

La couverture est mesurée sur tout le backend (hors tests, `db_backup/`, `migrations/`) avec un seuil global de **80 %** sur les instructions, branches, fonctions et lignes (`backend/jest.config.json`).

### Suite d'intégration sur vraie base

Les fichiers de `backend/__tests__/integration/` (`accounts`, `airplanes`, `content`, `security`) exécutent réellement le SQL des routes. Ils couvrent ce que la base simulée ne voit pas : syntaxe SQL, tris, recherche plein texte, calculs de dates, contraintes.

```bash
# Une fois : créer une base dédiée dont le nom finit par _it
createdb -U postgres -O vol_user vol_histoire_it

cd backend
IT_DATABASE_URL=postgres://vol_user:motdepasse@localhost:5432/vol_histoire_it npm test
```

- **Garde-fou** : si le nom de la base ne se termine pas par `_it`, la suite refuse de démarrer. Elle ne peut donc pas viser par erreur la base de développement.
- Chaque fichier de test recrée son propre schéma (`it_<suite>`) et y charge `db.sql`, un jeu de 13 fiches, la frise, `zz_backfill_relations.sql` (après la frise, qui repart d'une table vide) et des comptes de test. Rien n'est conservé d'une exécution à l'autre, aucune préparation manuelle n'est nécessaire.

## Frontend

```bash
cd frontend
npx jest                 # ou npm test
npx jest --coverage      # avec seuils (comme la CI)
```

Les modules exposent leurs fonctions par un `module.exports` conditionnel : chargés en `<script>` dans le navigateur, ils restent testables sous Jest.

La couverture porte sur **tout `js/**`**, sauf `js/dist/`, `js/vendor/` et `js/icons.js` (généré). Seuils de `frontend/jest.config.json` :

| | Instructions | Branches | Fonctions | Lignes |
|---|---|---|---|---|
| Global | 95 % | 85 % | 95 % | 95 % |
| Par fichier (plancher) | 80 % | 60 % | 80 % | 80 % |

Six tests sont volontairement en `test.skip` : ils démontrent des comportements dont la correction relève d'une décision encore ouverte.

Le test `vendor.test.js` compare `js/vendor/` aux versions de `frontend/node_modules`. S'il échoue après une mise à jour de dépendance, lancez `npm ci` dans `frontend/` puis `npm run build` à la racine.

## E2E (Playwright)

Les specs sont dans `e2e/tests/`. Elles tournent contre le backend, qui sert aussi les pages, sur une base **déterministe** remplie par deux scripts de seed.

Contraintes à respecter :

- **`NODE_ENV=test`** pour le serveur et les scripts de seed. `seed-test-data.js` refuse de tourner sans cette valeur et `seed-test-users.js` refuse tout environnement de production (il crée des comptes aux mots de passe triviaux). Côté serveur, ce mode désactive le limiteur de débit, sans quoi les specs qui enchaînent les appels API échouent en 429.
- **Port 3000**, et `http://localhost:3000` dans `ALLOWED_ORIGINS` : sur une autre origine, le rafraîchissement de session répond 403 et toutes les specs connectées échouent.
- Une base dédiée, chargée dans l'ordre de la CI.

```bash
# 1. Base de test (une fois, ou pour repartir de zéro)
createdb -U postgres -O vol_user vol_histoire_test
psql -U vol_user -d vol_histoire_test -f backend/db_backup/db.sql
(cd e2e && NODE_ENV=test DB_NAME=vol_histoire_test node seed-test-users.js)
(cd e2e && NODE_ENV=test DB_NAME=vol_histoire_test node seed-test-data.js)
psql -U vol_user -d vol_histoire_test -f backend/db_backup/timeline_events.sql

# 2. Navigateur (une fois)
(cd e2e && npx playwright install chromium)

# 3. Serveur de test, dans un premier terminal
cd backend && NODE_ENV=test DB_NAME=vol_histoire_test PORT=3000 node server.js

# 4. Specs, dans un second terminal
cd e2e && E2E_BASE_URL=http://localhost:3000 npm test
```

Les variables passées en ligne de commande l'emportent sur `backend/.env`. Sans `E2E_BASE_URL`, Playwright démarre lui-même `node server.js` en `NODE_ENV=test` sur le port 3000, ou réutilise un serveur qui y tourne déjà : assurez-vous alors qu'aucun autre serveur (par exemple en mode production) n'occupe ce port.

Autres modes : `npm run test:headed` (navigateur visible), `npm run test:ui` (interface Playwright).

## ESLint et html-validate

```bash
npm run lint         # ESLint sur backend/, frontend/js/ et scripts/ (hors dist et vendor)
npm run lint:fix
npx --yes html-validate@11.21.0 "frontend/*.html"
```

La configuration ESLint (`eslint.config.mjs`) distingue le backend et les scripts (CommonJS, Node) du frontend (navigateur). html-validate applique le jeu `html-validate:recommended` ; le dépôt est à zéro erreur.

## Intégration continue

Le workflow `.github/workflows/ci.yml` se déclenche sur chaque pull request vers `main` et chaque push sur `main`. Node est lu dans `.nvmrc`.

| Job | Contenu | Bloque si |
|---|---|---|
| `quality` | ESLint, html-validate, `npm run build`, puis comparaison des fichiers générés au dépôt | une erreur de lint ou de HTML ; un contrôle du minifieur CSS échoue ; **un fichier généré diffère** (`frontend/js/dist`, `frontend/js/vendor`, `frontend/css`, `frontend/js/app-version.js`, `frontend/js/shared/airplane-fields.js`) |
| `test` | `npm audit`, Jest backend avec couverture et intégration sur un service PostgreSQL 16, Jest frontend avec couverture | une vulnérabilité **high** dans les dépendances de production du backend, **critical** dans l'arbre complet du backend, **high** dans le frontend ; un test en échec ; un seuil de couverture non tenu |
| `e2e` | Base PostgreSQL seedée (`db.sql`, comptes, données, frise), backend démarré, Playwright | une spec en échec (une nouvelle tentative en CI) |
| `load` | `npm run test:load` | un test de charge en échec |
| `deploy` | Déploiement, sur push vers `main` uniquement, après les quatre jobs | voir [[Déploiement et release|Deploiement-et-release]] |

`e2e` et `load` attendent la réussite de `test`. Les rapports de couverture et de Playwright sont publiés comme artefacts pendant sept jours.

### « Fichiers générés à jour »

Le serveur de production ne lance aucun build : les bundles versionnés sont déployés tels quels. Toute modification d'un fichier source JS ou CSS doit donc être suivie de :

```bash
npm run build
git add frontend/js/dist frontend/js/vendor frontend/css frontend/js/app-version.js frontend/js/shared/airplane-fields.js
```

Le build est déterministe : s'il produit une différence en CI, c'est qu'un rebuild a été oublié (ou fait avec des `node_modules` périmés).

Le build CSS échoue aussi de lui-même sur deux erreurs silencieuses du minifieur : un `+` compacté dans un `calc()` et un sélecteur « `X :pseudo` » réduit en « `X:pseudo` ».
