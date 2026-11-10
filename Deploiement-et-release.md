# Déploiement et release

La production est mise à jour automatiquement à chaque push sur `main`, après réussite de toute la chaîne de tests. Cette page décrit la préparation d'une version, le fonctionnement du pipeline et la conduite à tenir pour les migrations et les retours arrière.

## Checklist de release

Le numéro de version (`MAJEUR.MINEUR.CORRECTIF`) apparaît à plusieurs endroits qui doivent rester alignés :

1. **`package.json`** de la racine, de `backend/` et de `e2e/` (champ `version`), et les `package-lock.json` correspondants :

   ```bash
   npm version 4.15.0 --no-git-tag-version
   (cd backend && npm version 4.15.0 --no-git-tag-version)
   (cd e2e && npm version 4.15.0 --no-git-tag-version)
   ```

   `frontend/package.json` ne sert qu'aux outils de test et de build : il garde sa propre version.

2. **`frontend/sw.js`** : la constante `CACHE_VERSION` (`'v4.15.0'`). Un test Jest vérifie qu'elle correspond au `package.json` racine.
3. **`backend/openapi.yaml`** : `info.version`.
4. **`README.md`** : le badge de version, et les chiffres (fiches, nations, conflits, tests) s'ils ont changé.
5. **Build** puis commit des fichiers générés :

   ```bash
   npm run build
   ```

   Le build réécrit notamment `frontend/js/app-version.js`, qui porte la version affichée par le site. Committez `frontend/js/dist/`, `frontend/js/vendor/`, `frontend/css/*.min.css`, `frontend/js/app-version.js` et `frontend/js/shared/airplane-fields.js` : le job `quality` échoue si l'un d'eux ne correspond pas aux sources.

6. Ouvrez la pull request vers `main` avec un titre en commit conventionnel, par exemple `feat: V4.15.0 — …` ou `fix: V4.14.2 — …`.

Le serveur vérifie la version après déploiement : `/api/config` doit renvoyer celle de `backend/package.json` du commit déployé.

## Branche `main` protégée

- Aucun push direct : tout passe par une **pull request**.
- Les jobs `quality`, `test`, `e2e` et `load` sont des **checks requis**, et la branche doit être à jour avec `main` avant la fusion.
- Les règles s'appliquent aussi aux administrateurs ; force-push et suppression de la branche sont interdits.

## Pipeline CI/CD

Défini dans `.github/workflows/ci.yml` (le détail des jobs de test est dans [[Tests et qualité|Tests-et-qualite]]). Le job `deploy` ne tourne que sur un **push vers `main`**, après `quality`, `test`, `e2e` et `load`.

1. **Un seul déploiement à la fois.** Un déploiement en cours n'est jamais annulé : une mise à jour interrompue laisserait le serveur à moitié à jour.
2. **Seul le commit testé est déployé.** Le job vérifie que son commit est toujours la tête de `main` ; si `main` a avancé entre-temps, il s'arrête sans rien faire et laisse le run du commit plus récent déployer après ses propres tests. Un run lent ne peut donc pas réinstaller une version plus ancienne.
3. **Sur le serveur**, par SSH (hôte, compte et clé sont des secrets du dépôt) :
   - le commit actuellement en ligne est noté, hors du dépôt, comme cible de retour arrière, et chaque déploiement est journalisé ;
   - d'éventuelles modifications locales sont mises de côté (`git stash`) avec un avertissement ;
   - le dépôt est placé exactement sur le commit testé (`git reset --hard <sha>`) ;
   - la version de Node du serveur est comparée à `.nvmrc` (avertissement en cas d'écart) ;
   - `npm ci --omit=dev` dans `backend/` ;
   - **seule l'application est redémarrée** : `pm2 restart vol-histoire`. Le serveur héberge d'autres applications : jamais `pm2 restart all`.
4. **Smoke tests** sur le site public :
   - `GET /api/health` : statut `ok` (base joignable) et processus démarré depuis **moins de 10 minutes**, preuve que le redémarrage a bien eu lieu ;
   - `GET /api/config` : la version servie est celle du commit déployé ;
   - `GET /` : page d'accueil en 200 ;
   - `GET /api/airplanes?limit=1` : API et données en 200.
5. **Retour arrière automatique** : si le déploiement ou un smoke test échoue, le job réinstalle le commit noté à l'étape 3, relance l'application, vérifie à nouveau `/api/health`, et **reste en échec** pour signaler l'incident.

Le pipeline ne lance aucun build : les bundles déployés sont ceux du dépôt, d'où le contrôle « fichiers générés à jour » du job `quality`.

## Retour arrière manuel

Pour un problème découvert après coup, le script `scripts/rollback.sh` se lance **sur le serveur**, dans le dossier de l'application, avec le compte qui déploie :

```bash
bash scripts/rollback.sh --list    # historique des derniers déploiements
bash scripts/rollback.sh           # revient au commit qui précédait le dernier déploiement
bash scripts/rollback.sh <sha>     # revient à un commit précis
```

Le script réinstalle les dépendances et ne redémarre que l'application. Ensuite, **faites un revert sur `main`** : sinon le prochain push redéploiera la version fautive.

Ni le retour arrière automatique ni le script **n'annulent une migration SQL**.

## Migrations SQL en production

Les migrations ne sont **jamais** jouées par le pipeline : elles sont manuelles.

1. **Sauvegarde d'abord** : `pg_dump` complet de la base, compressé, conservé hors du dossier de l'application.
2. **Jouer la migration avec le rôle propriétaire des tables.** Si ce rôle est un compte système qui ne peut pas lire le dossier de l'application, passez le fichier par l'entrée standard plutôt qu'avec `-f` :

   ```bash
   sudo -u postgres psql -d vol_histoire < backend/migrations/<fichier>.sql
   ```

3. Pour un ajout de fiches, suivez la séquence complète (`001`, `charger-fiches.js`, `zz_backfill_relations.sql`) décrite dans [[Base de données|Base-de-donnees]].
4. Si des données en cache sont concernées (statistiques, sitemap, éphéméride), videz le cache Redis correspondant ou attendez son expiration.

**Ordre vis-à-vis du déploiement.** Les migrations sont écrites **additives et compatibles avec le code précédent** (colonnes ajoutées, contraintes élargies, données corrigées) : on les joue **avant** de fusionner le code qui en a besoin. Le code en ligne continue de fonctionner pendant et après la migration, et un retour arrière du code reste sans risque puisque l'ancien code accepte le nouveau schéma. Une migration destructive (suppression ou renommage de colonne) se fait en deux temps : d'abord le code qui n'utilise plus la colonne, ensuite la migration.

## Configuration de production

Variables obligatoires en plus de celles du développement (voir `backend/.env.example`) :

- `NODE_ENV=production`. Sans lui, et sans erreur au démarrage : cookies de session sans `Secure`, documentation `/api/docs` exposée, métriques accessibles sans jeton, identifiants d'email non exigés ;
- identifiants d'email (`MAIL_USER`, `MAIL_PASS`), dont l'absence arrête le démarrage en production ;
- `HCAPTCHA_SECRET`, sans quoi la vérification du captcha est sautée ;
- `METRICS_TOKEN` pour `/api/metrics` et `/api/status` ;
- `ALLOWED_ORIGINS` et `FRONTEND_URL` sur l'URL publique du site.

Après toute modification de `.env` ou de fichiers HTML hors déploiement, redémarrez l'application seule (`pm2 restart vol-histoire --update-env`).
