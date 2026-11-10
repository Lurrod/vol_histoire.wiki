# Installation locale

Cette page décrit une installation complète sur un poste de développement : base PostgreSQL avec tout le catalogue, backend, et build des fichiers front.

## Prérequis

| Outil | Version | Remarque |
|---|---|---|
| Node.js | 24 | Fixée par `.nvmrc` et par le champ `engines` des `package.json` (`>=24 <25`). Avec nvm : `nvm use`. |
| PostgreSQL | 16 | Version utilisée par l'intégration continue. |
| Redis | facultatif | Sans Redis, limiteurs et cache fonctionnent en mémoire. |
| Python 3 | facultatif | Seulement pour régénérer les icônes (`scripts/build-icons.py`). |

## 1. Récupérer le code et installer les dépendances

```bash
git clone https://github.com/Lurrod/vol_histoire.git
cd vol_histoire
npm ci                      # racine : esbuild, ESLint, sharp
(cd frontend && npm ci)     # DOMPurify et Sentry, copiés dans js/vendor/ au build
(cd backend && npm ci)      # serveur
(cd e2e && npm ci)          # facultatif : tests Playwright
```

## 2. Configurer `backend/.env`

```bash
cp backend/.env.example backend/.env
```

`backend/.env.example` liste et commente toutes les variables lues par le code, avec des valeurs factices. Le fichier `.env` n'est jamais versionné.

**Obligatoires** (le serveur refuse de démarrer sans elles) :

| Variable | Rôle |
|---|---|
| `DB_USER`, `DB_HOST`, `DB_NAME`, `DB_PASSWORD` | Connexion PostgreSQL (`DB_PORT` facultatif, 5432 par défaut) |
| `JWT_SECRET`, `REFRESH_SECRET` | Secrets de signature des jetons, **32 caractères minimum** chacun |

Pour générer un secret :

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

**Réglages recommandés en local** :

```ini
DB_SSL=false                              # base locale sans TLS
PORT=3000
ALLOWED_ORIGINS=http://localhost:3000     # l'origine depuis laquelle vous ouvrez le site
FRONTEND_URL=http://localhost:3000        # base des liens envoyés par email
```

`ALLOWED_ORIGINS` doit contenir l'origine réellement utilisée dans le navigateur. Si vous ouvrez le site sur `http://localhost:3000` alors que la variable ne contient que `http://localhost:8080` (valeur de l'exemple), les requêtes d'écriture et le rafraîchissement de session répondent 403 « Origine non autorisée ».

Les autres variables (email, hCaptcha, Redis, Sentry, jeton de métriques) sont facultatives en développement : sans identifiants d'email, le mailer passe en mode muet ; sans secret hCaptcha, la vérification est sautée. Elles sont **obligatoires en production** (voir [[Déploiement et release|Deploiement-et-release]]).

## 3. Créer la base

`db.sql` accorde des droits au rôle `vol_user` sur la base `vol_histoire`. Le plus simple est de garder ces deux noms en local :

```bash
# En super-utilisateur PostgreSQL
psql -U postgres -c "CREATE ROLE vol_user LOGIN PASSWORD 'change-me'"
createdb -U postgres -O vol_user vol_histoire
```

Sous Windows, forcez l'encodage du client avant tout `psql`, sinon les noms accentués (« Étendard IV », « Super Mystère B2 ») arrivent corrompus :

```bash
export PGCLIENTENCODING=UTF8        # Git Bash
# $env:PGCLIENTENCODING = 'UTF8'    # PowerShell
```

## 4. Charger le schéma et le catalogue

L'ordre compte. Tout se trouve dans `backend/db_backup/` :

| Étape | Fichier | Pourquoi à cet endroit |
|---|---|---|
| 1 | `db.sql` | Schéma complet, déclencheurs, index, et **tout le référentiel** (pays, conflits, constructeurs, types, missions, armements, technologies). |
| 2 | les 434 fiches (`a10_thunderbolt.sql` … `yfq42_dark_merlin.sql`) | Chaque fiche est autonome et ne référence que le référentiel. |
| 3 | `timeline_events.sql` | Les 54 événements de la frise retrouvent leur appareil par son nom : les fiches doivent être présentes. Le fichier vide la table avant de la remplir. |
| 4 | `zz_backfill_relations.sql` | Filiations, rivalités, rattachements de conflits ajoutés et rattachements complémentaires de la frise. Il exige que tous les appareils existent, et doit passer **après** la frise, puisque celle-ci repart d'une table vide. |

```bash
DB="psql -U vol_user -d vol_histoire -q"
cd backend/db_backup

$DB -f db.sql
for f in *.sql; do
  case "$f" in db.sql|timeline_events.sql|zz_backfill_relations.sql) continue ;; esac
  $DB -f "$f"
done
$DB -f timeline_events.sql
$DB -f zz_backfill_relations.sql
```

Une simple boucle alphabétique sur `*.sql` (après `db.sql`) donne aussi un résultat correct : `timeline_events.sql` y passe avant les fiches dont le nom le suit (`tornado.sql`, `tu_*.sql`…), mais `zz_backfill_relations.sql`, chargé en dernier grâce à son préfixe, complète les rattachements restés vides.

Vérifiez ensuite le résultat :

```sql
SELECT count(*) FROM airplanes;                       -- 434
SELECT count(*) FROM wars;                            -- 61
SELECT name FROM airplanes
 WHERE id_manufacturer IS NULL OR country_id IS NULL OR type IS NULL;   -- aucune ligne
```

Pour une base **déjà installée** qu'il faut mettre à niveau, ne rechargez pas tout : suivez [[Base de données|Base-de-donnees]], section Migrations.

## 5. Construire les fichiers front

Les bundles JS/CSS sont versionnés dans le dépôt, un clone est donc utilisable tel quel. Après toute modification d'un fichier source JS ou CSS :

```bash
npm run build      # depuis la racine : build-js.js puis build-css.js
```

Autres générateurs, à lancer seulement quand leur source change :

```bash
python scripts/build-icons.py     # après ajout d'une icône dans ICONS_RAW
node scripts/build-map.js         # après ajout d'un pays dans db.sql (planisphère)
node scripts/convert-images.js    # après ajout d'une photo (WebP, AVIF, vignettes)
```

## 6. Lancer

```bash
cd backend
npm start
```

Le site complet est alors sur <http://localhost:3000> : pages, API (`/api/...`) et, hors production, la documentation Swagger sur <http://localhost:3000/api/docs>.

### Pourquoi passer par le backend et pas par un serveur statique

Le backend ne se contente pas de servir des fichiers : il insère l'en-tête et le pied de page (`frontend/partials/`), versionne les URL des CSS/JS, pose le nonce CSP sur les scripts et les styles, et fait le rendu serveur des fiches et des conflits. Ouverte avec `live-server` ou en fichier local, une page n'a ni en-tête ni pied de page, et ses scripts peuvent être bloqués.

Le HTML est mis en cache **au démarrage** : après modification d'un fichier `.html` ou d'un partial, redémarrez le backend (un rechargement forcé du navigateur ne suffit pas).

## Problèmes fréquents

| Symptôme | Cause probable |
|---|---|
| `JWT_SECRET doit faire au moins 32 caractères` au démarrage | Secret trop court dans `.env`. |
| 403 « Origine non autorisée » | L'origine du navigateur n'est pas dans `ALLOWED_ORIGINS`. |
| Noms accentués illisibles en base | `PGCLIENTENCODING=UTF8` oublié lors du chargement. |
| Appareils sans constructeur, pays ou type | Référence absente du référentiel au moment du chargement : voir [[Base de données|Base-de-donnees]], Pièges. |
| `npm run build` échoue (« introuvable dans frontend/node_modules ») | `frontend/node_modules` absent : `cd frontend && npm ci`. |
| Le build modifie `js/vendor/` sans raison, ou le test `vendor.test.js` échoue | `frontend/node_modules` plus ancien que `frontend/package-lock.json` (après une mise à jour de dépendance) : `cd frontend && npm ci`. |
