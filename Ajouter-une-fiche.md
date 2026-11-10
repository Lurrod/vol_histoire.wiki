# Ajouter une fiche

Cette page décrit la procédure complète pour ajouter un appareil au catalogue, de la vérification préalable jusqu'à la mise à niveau des bases déjà installées. Elle s'appuie sur [[Base de données|Base-de-donnees]], à lire d'abord.

Fiche modèle récente et complète (technologies, armement, missions, conflits, photo sous licence CC BY-SA) : [`backend/db_backup/sea_fury.sql`](https://github.com/Lurrod/vol_histoire/blob/main/backend/db_backup/sea_fury.sql), ajoutée avec les lots 25 à 28 (v4.12.0). Pour un appareil dont les données ne sont pas publiées, voir aussi `yfq42_dark_merlin.sql` du même lot.

## Vue d'ensemble

| Étape | Fichiers touchés |
|---|---|
| 1. Vérifier l'absence de doublon | aucun |
| 2. Compléter le référentiel | `backend/db_backup/db.sql`, section 2 de `backend/migrations/001_mise_a_niveau.sql` |
| 3. Choisir et préparer la photo | `frontend/assets/airplanes/` |
| 4. Écrire la fiche | `backend/db_backup/<appareil>.sql` |
| 5. Relations et conflits ajoutés | `backend/db_backup/zz_backfill_relations.sql` |
| 6. Propager aux bases installées | sections 3, 4 et 5 de `001_mise_a_niveau.sql` |
| 7. Contrôler | base neuve, requêtes, site, tests |

## 1. Vérifier l'absence de doublon

`airplanes.name` n'a pas de contrainte d'unicité, et une fiche peut en écraser une autre si elle reprend le même nom de fichier ou d'image. Avant d'écrire quoi que ce soit, vérifiez trois identifiants **exacts** (une recherche par sous-chaîne ne suffit pas : « Mitsubishi F-1 » est un préfixe de « Mitsubishi F-15J ») :

```bash
ls backend/db_backup/ | grep -x 'sea_fury.sql'                    # nom de fichier SQL
ls frontend/assets/airplanes/ | grep -x 'hawker-sea-fury.jpg'      # nom d'image
grep -l "^    'Hawker Sea Fury',$" backend/db_backup/*.sql          # nom exact en base
```

Vérifiez aussi les variantes déjà présentes (versions navalisées, versions nationales, prototypes) : si l'appareil n'est qu'une variante, il a sa place dans le champ `variants` de la fiche existante.

## 2. Compléter le référentiel

Toute référence utilisée par la fiche doit exister dans `db.sql` **avant** les fiches : pays, constructeur, type, mission, armement, technologie, conflit. **Ne déclarez jamais une entrée de référentiel dans la fiche elle-même**, même si elle ne sert qu'à elle : les fiches sont chargées par ordre alphabétique, et une entrée locale resterait invisible des fiches chargées avant, qui entreraient en base avec une clé étrangère nulle ou perdraient leurs liaisons, sans erreur.

Pour chaque nouvelle entrée :

1. ajoutez-la au bloc `INSERT` correspondant de `db.sql` ;
2. ajoutez-la, gardée, à la **section 2** de `backend/migrations/001_mise_a_niveau.sql`, pour les bases déjà installées :

   ```sql
   INSERT INTO manufacturer (name, name_en, country_id, code)
   SELECT 'Hawker', 'Hawker', (SELECT id FROM countries WHERE code = 'GBR'), 'HAW'
   WHERE NOT EXISTS (SELECT 1 FROM manufacturer WHERE code = 'HAW');
   ```

Points d'attention :

- **Code constructeur unique** : `manufacturer.code` porte une contrainte d'unicité, et un doublon interrompt tout `db.sql`. Vérifiez qu'il est libre (`CAC` est Chengdu ; le Commonwealth Aircraft Corporation est `CWA`).
- **Corée** : un appareil sud-coréen utilise `ROK`, pas `KOR` (réservé à la guerre de Corée).
- **Nouvelle nation de conception** :
  - ajoutez le pays à `db.sql` et à la section 2 de la migration ;
  - déposez son drapeau `frontend/assets/flags/<code-alpha2>.png` (PNG de 80 px de large) ;
  - complétez la table `frontend/js/shared/alpha3.js` (code alpha-3 vers alpha-2). Sans cette entrée, le drapeau disparaît des cartes sans aucun message ;
  - régénérez le planisphère : `node scripts/build-map.js`.
- Remplissez toujours les colonnes `_en` du référentiel.

## 3. Choisir et préparer la photo

La photo vient de [Wikimedia Commons](https://commons.wikimedia.org/).

**Critères d'acceptation**

- **Licence libre** : domaine public, CC0, CC BY ou CC BY-SA. Rien d'autre (pas de GFDL seule, pas de licence non commerciale, pas de « fair use »).
- **Définition** : au moins 1 400 px de large, format paysage.
- **De préférence en vol**. Une photo au sol est acceptable si aucune photo en vol libre n'existe.

**Ouvrez l'image et regardez-la en entier avant de la retenir.** Le titre du fichier Commons ne dit pas ce que montre la photo. Motifs de rejet observés :

- filigrane ou signature incrustés dans l'image ;
- sujet tronqué ou absent : gros plan de tuyère, de nez ou de cockpit, appareil réduit à un point dans le ciel, avion caché derrière une bâche ou des barrières ;
- mauvais appareil : une recherche plein texte « An-12 » ramène aussi des An-124. Préférez la recherche par catégorie Commons ;
- maquette, rendu 3D, épave, appareil civil quand la fiche décrit la version militaire.

Si aucune photo ne passe ces critères, l'appareil n'est pas ajouté : mieux vaut une fiche de moins qu'une photo médiocre ou dont les droits sont douteux.

**Préparation**

1. Enregistrez le fichier sous `frontend/assets/airplanes/<nom-en-tirets>.jpg` (exemple : `hawker-sea-fury.jpg`).
2. Réduisez-le à 1 600 px de large et recompressez-le :

   ```bash
   node scripts/optimize-jpg.js --only hawker-sea-fury    # JPG de plus de 200 Ko ; --dry pour simuler
   ```

3. Produisez les formats WebP et AVIF et les vignettes de 320 px (`thumbs/<nom>.webp` et `.avif`) :

   ```bash
   node scripts/convert-images.js --only hawker-sea-fury
   ```

   `--only` filtre par sous-chaîne du nom de fichier. Sans option, le script traite toutes les photos dont les formats dérivés sont absents ou plus anciens que le JPG.

   Les vignettes sont indispensables : un `<source>` de `<picture>` qui renvoie 404 ne retombe pas sur l'`<img>`, et la carte de l'appareil afficherait un cadre vide.

4. Versionnez les cinq fichiers : `.jpg`, `.webp`, `.avif`, `thumbs/*.webp`, `thumbs/*.avif`.

**Attribution** : notez l'auteur, la licence exacte et l'URL de la page Commons. Ils iront dans l'en-tête de la fiche et dans les colonnes `image_credit` / `image_licence`, affichées en légende sous la photo. Changer de photo sans changer l'auteur produirait une attribution fausse, ce que les licences CC interdisent.

## 4. Écrire la fiche

Créez `backend/db_backup/<nom_en_underscores>.sql` (exemple : `sea_fury.sql`). Le fichier suit toujours la même structure.

### En-tête

```sql
-- Hawker Sea Fury
--
-- Photo : Hawker Sea Fury T20 VX280 VL-120 (G-RNHF) (7297364024).jpg
--   licence CC BY-SA 2.0 — Alan Wilson
--   https://commons.wikimedia.org/wiki/File:Hawker_Sea_Fury_T20_VX280_VL-120_(G-RNHF)_(7297364024).jpg
```

### Insertion de l'appareil

Un `INSERT INTO airplanes` avec l'identité et la carrière : `name`, `name_en`, `complete_name(_en)`, `little_description(_en)` (une phrase d'accroche), `image_url` (`'/assets/airplanes/hawker-sea-fury.jpg'`), `description` et `description_en` (le récit), `country_id`, les trois dates, `max_speed` (km/h), `max_range` (km), `id_manufacturer`, `id_generation`, `type`, `status` et `status_en`.

Toutes les références passent par une sous-requête sur le référentiel :

```sql
    (SELECT id FROM countries WHERE code = 'GBR'),
    ...
    (SELECT id FROM manufacturer WHERE code = 'HAW'),
    (SELECT id FROM generation WHERE generation = 1),
    (SELECT id FROM type WHERE name = 'Chasseur'),
    'Retiré',
    'Retired'
```

`name` devient la clé de toutes les autres instructions : choisissez-le une fois pour toutes.

### Récit (strate 5)

`description` et `description_en` sont en Markdown, écrits comme chaînes `E'…'` (`\n` pour les sauts de ligne, apostrophe doublée `''`). Les fiches suivent quatre sections :

```
## Genèse            / ## Genesis
## Conception        / ## Design
## Carrière opérationnelle / ## Operational career
## Place dans l'histoire   / ## Place in history
```

Le rendu accepte `##` et `###`, le **gras**, l'*italique*, les listes `- ` et les liens `[texte](url)`. Écrivez des faits vérifiables, datés, sans superlatifs. La typographie française (espaces insécables, apostrophes) est appliquée à l'affichage : saisissez des espaces et apostrophes ordinaires.

### Liaisons

Un `INSERT` par table de liaison, chaque ligne retrouvant l'appareil par son nom :

```sql
-- Technologies
INSERT INTO airplane_tech (id_airplane, id_tech) VALUES
((SELECT id FROM airplanes WHERE name = 'Hawker Sea Fury'), (SELECT id FROM tech WHERE name = 'Système navalisé'));
-- Armement
INSERT INTO airplane_armement (id_airplane, id_armement) VALUES
((SELECT id FROM airplanes WHERE name = 'Hawker Sea Fury'), (SELECT id FROM armement WHERE name = 'Hispano-Suiza HS.404'));
-- Missions
INSERT INTO airplane_missions (id_airplane, id_mission) VALUES
((SELECT id FROM airplanes WHERE name = 'Hawker Sea Fury'), (SELECT id FROM missions WHERE name = 'Appui aérien rapproché'));
-- Conflits
INSERT INTO airplane_wars (id_airplane, id_wars) VALUES
((SELECT id FROM airplanes WHERE name = 'Hawker Sea Fury'), (SELECT id FROM wars WHERE name = 'Guerre de Corée'));
```

Une seule référence absente fait échouer tout l'`INSERT` concerné : copiez les noms exacts depuis `db.sql`. Un appareil sans armement (transport, drone de reconnaissance) n'a simplement pas de bloc armement.

**Règle des conflits** : un appareil n'est rattaché à un conflit **que si sa propre fiche raconte cet engagement**. Pas de rattachement par association (« l'aviation de ce pays a combattu là ») ni par analogie avec un appareil voisin. Si l'engagement est incertain, ne le rattachez pas et ne l'écrivez pas.

### Enrichissement (strates 1, 2, 3, 4 et 6)

Un `UPDATE` unique entre `BEGIN;` et `COMMIT;`, qui écrit **toutes** les colonnes, `NULL` compris :

```sql
BEGIN;

UPDATE airplanes SET
  -- Strate 1 : fiche technique étendue
  length            = 10.57,
  wingspan          = 11.7,
  ...
  crew              = 1,

  -- Strate 2 : motorisation
  engine_name       = 'Bristol Centaurus XVIIC',
  engine_count      = 1,
  engine_type       = 'Moteur à pistons en étoile, 18 cylindres',
  engine_type_en    = '18-cylinder radial piston engine',
  thrust_dry        = NULL,
  thrust_wet        = NULL,

  -- Strate 3 : production & service
  production_start  = 1945,
  production_end    = 1955,
  units_built       = 864,
  ...
  variants          = E'- **Sea Fury F.10** : ...',
  variants_en       = E'- **Sea Fury F.10** : ...',

  -- Strate 4 : qualitatif
  nickname          = 'Sea Fury',

  -- Strate 6 : médias externes et attribution de la photo
  wikipedia_fr      = 'https://fr.wikipedia.org/wiki/Hawker_Sea_Fury',
  wikipedia_en      = 'https://en.wikipedia.org/wiki/Hawker_Sea_Fury',
  youtube_showcase  = NULL,
  manufacturer_page = NULL,
  image_credit      = 'Alan Wilson',
  image_licence     = 'CC BY-SA 2.0'
WHERE name = 'Hawker Sea Fury';

COMMIT;
```

Règles :

- **Une valeur inconnue reste `NULL`**, jamais estimée. Si un programme ne publie pas ses données, écrivez-le dans `variants` plutôt que d'inventer.
- Respectez les unités (m, m², kg, m/s, km, kN **par moteur**) et les contraintes `CHECK` (chronologie, `mtow >= empty_weight`, `thrust_wet >= thrust_dry`, `combat_radius <= max_range`, `crew` 1 à 35, `engine_count` 1 à 10 en comptant tous les moteurs installés). Une violation annule tout le bloc : l'appareil resterait en base sans ses caractéristiques.
- `predecessor_id`, `successor_id` et `rival_id` ne s'écrivent **pas** ici (voir étape 5).

### Furtivité

En fin de fichier :

```sql
UPDATE airplanes SET stealth_level = 'aucune' WHERE name = 'Hawker Sea Fury';
```

Valeurs : `aucune`, `reduite`, `moderee`, `elevee`, `tres_elevee`.

## 5. Relations et conflits ajoutés : `zz_backfill_relations.sql`

Les filiations et rivalités se déclarent uniquement dans `zz_backfill_relations.sql`, chargé après toutes les fiches. Ajoutez un bloc pour le nouvel appareil, avec la garde `IS DISTINCT FROM` :

```sql
UPDATE airplanes SET
  predecessor_id = NULL,
  successor_id   = (SELECT id FROM airplanes WHERE name = 'A-7 Corsair II'),
  rival_id       = NULL
WHERE name = 'A-1 Skyraider'
  AND (predecessor_id, successor_id, rival_id)
      IS DISTINCT FROM
      (NULL, (SELECT id FROM airplanes WHERE name = 'A-7 Corsair II'), NULL);
```

Mettez aussi à jour les appareils existants concernés : si la nouvelle fiche est le successeur d'un appareil déjà présent, ce dernier doit pointer vers elle. Respectez la convention : prédécesseur et successeur dans le service du même opérateur, rival contemporain et concurrent direct.

Ce fichier porte aussi les rattachements de conflits **ajoutés après coup** à des appareils existants (par exemple lors de l'ajout d'un conflit au référentiel), sous la forme `INSERT … SELECT … ON CONFLICT DO NOTHING`. Les conflits propres à la nouvelle fiche restent dans la fiche.

Enfin, si un événement de la frise cite nommément l'appareil, rattachez-le dans la section prévue :

```sql
UPDATE timeline_events SET airplane_id = (SELECT id FROM airplanes WHERE name = 'MiG-15')
WHERE title_fr = 'Corée — la guerre redevient ciel' AND airplane_id IS NULL;
```

## 6. Propager aux bases déjà installées

Une base installée ne rejoue pas `db.sql`. La nouvelle fiche y arrive par `charger-fiches.js`, mais plusieurs données doivent aussi figurer dans `001_mise_a_niveau.sql`, chaque instruction gardée par `IS DISTINCT FROM` ou `NOT EXISTS` :

| Section de `001` | Ce qu'on y ajoute |
|---|---|
| 2. Référentiel | Toute entrée ajoutée à `db.sql` à l'étape 2. |
| 3. Niveau de furtivité | `UPDATE airplanes SET stealth_level = '…' WHERE name = '…' AND stealth_level IS DISTINCT FROM '…';` |
| 4. Crédits photo | `UPDATE airplanes SET image_credit = '…', image_licence = '…' WHERE name = '…' AND (image_credit, image_licence) IS DISTINCT FROM ('…', '…');` |
| 5. Réparation | Réaffirmation du constructeur : `UPDATE airplanes a SET id_manufacturer = m.id FROM manufacturer m WHERE m.code = '…' AND a.name = '…' AND a.id_manufacturer IS DISTINCT FROM m.id;` |

Séquence à jouer sur une base installée (voir [[Déploiement et release|Deploiement-et-release]] pour la production) :

```bash
psql -U vol_user -d vol_histoire -f backend/migrations/001_mise_a_niveau.sql
node backend/migrations/charger-fiches.js --dry-run   # doit lister la nouvelle fiche
node backend/migrations/charger-fiches.js
psql -U vol_user -d vol_histoire -f backend/db_backup/zz_backfill_relations.sql
```

## 7. Contrôler

1. **Charger la fiche seule avec arrêt sur erreur**, sur une base où elle n'est pas encore :

   ```bash
   psql -U vol_user -d vol_histoire -v ON_ERROR_STOP=1 -f backend/db_backup/sea_fury.sql
   ```

   Sans `ON_ERROR_STOP`, `psql` continue après une erreur et un `INSERT` de liaison raté peut passer inaperçu.

2. **Installation neuve** : rechargez une base vide dans l'ordre de [[Installation locale|Installation-locale]] et vérifiez qu'elle donne le même résultat que le chemin de migration.

3. **Requêtes de contrôle** de [[Base de données|Base-de-donnees]] : aucune clé étrangère nulle, aucun nom en double, attribution présente. Comparez aussi les noms cités par `zz_backfill_relations.sql` à ceux de la base.

4. **Sur le site** : ouvrez `/details/<slug>-<id>` en français puis avec `?lang=en`. Vérifiez la photo et sa légende, la vignette dans le hangar, le drapeau, les filiations, les conflits (chaque conflit mène à `/conflits/<slug>`), le récit et les variantes.

5. **Tests et build** :

   ```bash
   (cd backend && npm test)
   npm run build        # seulement si des fichiers JS/CSS ont changé (alpha3.js…)
   ```

6. **Chiffres affichés** : si le nombre de fiches, de nations ou de conflits change, mettez à jour le `README.md` (accroche et tableaux) et les textes qui le citent.
