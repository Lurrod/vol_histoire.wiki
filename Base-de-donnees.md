# Base de données

PostgreSQL, interrogé en SQL brut par `pg`. Tout le SQL de l'application vit dans `backend/repositories/` et n'utilise que des requêtes paramétrées (`$1, $2…`).

Le schéma canonique est `backend/db_backup/db.sql`. Toute modification de table doit y être reportée, ainsi que dans une migration pour les bases déjà installées.

## Tables

**Catalogue**

| Table | Contenu |
|---|---|
| `airplanes` | Une ligne par appareil (434). Voir le détail des colonnes ci-dessous. |
| `countries` | Pays (42) : nom français canonique `name`, `name_en`, code `code` sur trois lettres. Sert aux nations de conception comme aux pays des conflits. |
| `manufacturer` | Constructeurs (111), avec un `code` unique (`HAW`, `GA`, `DHC`…) et un pays. |
| `generation` | Générations 1 à 5 des avions à réaction. |
| `type` | Types (12) : Chasseur, Bombardier, Reconnaissance, Intercepteur, Multirôle, Appui aérien, Entraîneur, Guerre électronique, Drone de combat, Transport, Ravitailleur, Recherche. |
| `wars` | Conflits (61), avec dates et pays de localisation. |
| `missions` | Missions (20), nom unique. |
| `armement`, `tech` | Armements et technologies citables par les fiches. |
| `timeline_events` | Les 54 événements de la frise, rattachés ou non à un appareil. |

**Liaisons** (clé primaire composée, `ON DELETE CASCADE`) : `airplane_armement`, `airplane_tech`, `airplane_wars`, `airplane_missions`.

**Comptes et sessions**

| Table | Contenu |
|---|---|
| `roles` | `admin` (1), `editeur` (2), `utilisateur` (3). |
| `users` | Comptes : hachage bcrypt du mot de passe, rôle, email vérifié, compteur d'échecs et verrouillage, `token_version`. |
| `refresh_tokens` | Une ligne par refresh token (identifiant `jti`), révocation, date de rotation, expiration. |
| `email_tokens` | Jetons envoyés par email (vérification, réinitialisation, changement d'adresse), **stockés hachés** (SHA-256). |
| `favorites` | Couples utilisateur / appareil. |

Deux déclencheurs mettent à jour `updated_at` sur `users` et `airplanes`. La date `updated_at` d'un appareil alimente le `lastmod` du sitemap.

### Colonnes de `airplanes`

Les colonnes sont regroupées en strates d'enrichissement :

| Strate | Colonnes |
|---|---|
| Identité et carrière | `name`, `name_en`, `complete_name(_en)`, `little_description(_en)`, `image_url`, `country_id`, `id_manufacturer`, `id_generation`, `type`, `status(_en)`, `date_concept`, `date_first_fly`, `date_operationel`, `max_speed` (km/h), `max_range` (km) |
| 1. Fiche technique | `length`, `wingspan`, `height` (m), `wing_area` (m²), `empty_weight`, `mtow` (kg), `service_ceiling` (m), `climb_rate` (m/s), `g_limit_pos`, `g_limit_neg`, `combat_radius` (km), `crew` |
| 2. Motorisation | `engine_name`, `engine_count` (tous les moteurs installés), `engine_type(_en)`, `thrust_dry`, `thrust_wet` (kN par moteur) |
| 3. Production | `production_start`, `production_end`, `units_built`, `unit_cost_usd`, `unit_cost_year`, `operators_count`, `variants(_en)` |
| 4. Qualitatif | `stealth_level`, `nickname`, `predecessor_id`, `successor_id`, `rival_id` |
| 5. Récit | `description`, `description_en` (Markdown) |
| 6. Médias | `wikipedia_fr`, `wikipedia_en`, `youtube_showcase`, `manufacturer_page`, `image_credit`, `image_licence` |

`search_vector` est une colonne générée (`GENERATED ALWAYS … STORED`) qui pondère nom, nom complet, résumé et récit dans les deux langues, indexée en GIN. Elle se recalcule à chaque écriture, y compris depuis le formulaire d'administration.

Vocabulaire fixé :

- `status` : `En service`, `En développement`, `Retiré`, `Annulé` (traductions `In service`, `In development`, `Retired`, `Cancelled` dans `status_en`) ;
- `stealth_level` : `aucune`, `reduite`, `moderee`, `elevee`, `tres_elevee`. `aucune` est une valeur explicite (« pas de mesure de réduction de signature »), pas un synonyme d'« inconnu » ;
- une valeur numérique inconnue reste `NULL`, jamais estimée.

### Contraintes `CHECK` sur `airplanes`

Quinze contraintes protègent la cohérence : l'énumération de `stealth_level`, plus quatorze contraintes nommées `chk_airplanes_*` :

- chronologie : premier vol après le concept, mise en service après le premier vol, fin de production après le début ;
- masses positives et `mtow >= empty_weight` ;
- dimensions, performances et poussées strictement positives, `thrust_wet >= thrust_dry`, `combat_radius <= max_range` ;
- facteurs de charge : positif `> 0`, négatif `< 0` ;
- `crew` entre 1 et 35, `engine_count` entre 1 et 10, `units_built >= 0`, `unit_cost_year` entre 1940 et 2100 ;
- pas d'auto-référence dans `predecessor_id`, `successor_id`, `rival_id`.

Une fiche qui viole une contrainte voit son bloc d'enrichissement annulé : vérifiez ces bornes avant d'écrire.

## Conventions

- **Noms de tables** : pluriel anglais pour les nouvelles tables (`airplanes`, `countries`, `users`) ; quelques tables historiques gardent leur nom (`manufacturer`, `armement`, `type`).
- **Clés étrangères** : `ON DELETE SET NULL` ou `CASCADE`.
- **Les fiches sont autonomes** : chaque `db_backup/<appareil>.sql` contient tout ce qu'il faut pour insérer l'appareil, ses liaisons et son enrichissement, en ne référençant que le référentiel.
- **Le référentiel se déclare uniquement dans `db.sql`** : pays, conflits, constructeurs, types, missions, armements, technologies. Jamais dans une fiche, même pour une entrée qui ne sert qu'à un appareil (voir Pièges).
- **`zz_backfill_relations.sql` est la source unique** de `predecessor_id`, `successor_id` et `rival_id`, et des rattachements de conflits ajoutés après coup. Ces colonnes ne doivent pas réapparaître dans les fiches. Le préfixe `zz` le fait passer en dernier dans un chargement alphabétique, une fois tous les appareils présents.
- **Convention de filiation** : `predecessor` / `successor` désignent l'appareil directement remplacé ou remplaçant dans le service de l'opérateur, restreint au catalogue (`NULL` = pas d'équivalent en base). `rival` désigne un concurrent direct ou un design contemporain opposé. L'asymétrie est normale : un appareil qui en remplace plusieurs n'en affiche qu'un.
- **Clé de jointure par nom** : fiches, frise et relations retrouvent un appareil par `airplanes.name`. Cette colonne n'a **pas** de contrainte d'unicité : un nom en double ou mal orthographié ne lève aucune erreur.

## Migrations

`backend/migrations/` contient les scripts destinés aux bases **déjà installées**. Une installation neuve n'en a pas besoin : `db.sql` et les fiches contiennent déjà le résultat.

| Fichier | Contenu |
|---|---|
| `001_mise_a_niveau.sql` | Migration unique de mise à niveau, en sept sections : schéma, référentiel, niveau de furtivité, crédits photo, réparation des liaisons, corrections d'audit, contraintes `CHECK`. |
| `charger-fiches.js` | Charge les fiches absentes de la base (comparaison sur le nom), une transaction par fiche. `--dry-run` liste sans écrire. |
| `002_securite_sessions.sql` | `users.token_version`, `refresh_tokens.rotated_at`, jetons de changement d'email. |
| `003_jetons_haches.sql` | Passage de `email_tokens.token` (en clair) à `token_hash` (SHA-256) ; les jetons en cours sont hachés sur place, donc restent valides. |

Ordre de mise à niveau :

```bash
psql -U vol_user -d vol_histoire -f backend/migrations/001_mise_a_niveau.sql
node backend/migrations/charger-fiches.js --dry-run
node backend/migrations/charger-fiches.js
psql -U vol_user -d vol_histoire -f backend/db_backup/zz_backfill_relations.sql
psql -U vol_user -d vol_histoire -f backend/migrations/002_securite_sessions.sql
psql -U vol_user -d vol_histoire -f backend/migrations/003_jetons_haches.sql
```

- `001` passe **avant** les fiches : il apporte les colonnes (`image_credit`, `image_licence`) et les entrées de référentiel qu'elles utilisent.
- `zz_backfill_relations.sql` passe **après** les fiches, puisqu'il résout des appareils par leur nom.
- `002` puis `003`, dans cet ordre. Si les tables appartiennent à un autre rôle que celui de l'application, jouez-les avec le rôle propriétaire.

Règles communes à tous ces scripts :

- **Rejouables** : chaque instruction est gardée (`IF NOT EXISTS`, `WHERE NOT EXISTS`, `ON CONFLICT DO NOTHING`). Un second passage ne change rien.
- **Gardes `IS DISTINCT FROM`** : tout `UPDATE airplanes` ne touche que les lignes réellement modifiées, par exemple :

  ```sql
  UPDATE airplanes SET stealth_level = 'reduite'
   WHERE name = 'General Atomics YFQ-42A Dark Merlin'
     AND stealth_level IS DISTINCT FROM 'reduite';
  ```

  Sans cette garde, le déclencheur daterait `updated_at` du jour pour toutes les fiches à chaque rejeu, et le `lastmod` du sitemap deviendrait faux. Toute nouvelle instruction doit suivre la même règle.
- **Additives et compatibles** : une migration ne doit pas casser la version précédente du code, qui peut tourner pendant ou après la migration (retour arrière). Voir [[Déploiement et release|Deploiement-et-release]].
- `001` s'interrompt sans rien modifier si la base contient des valeurs hors des bornes au moment de poser les contraintes `CHECK`.

## Pièges connus

### Clés étrangères nulles, sans erreur

`country_id`, `id_manufacturer`, `type` et `id_generation` sont **nullables**, et les fiches les remplissent par sous-requête :

```sql
(SELECT id FROM manufacturer WHERE code = 'HAW')
```

Si la référence n'existe pas encore au moment où la fiche est chargée, la sous-requête renvoie `NULL` et l'appareil entre en base **sans constructeur, sans erreur**. Comme les fiches sont chargées par ordre alphabétique, une référence déclarée par une fiche chargée plus tard n'est vue que des fiches suivantes. C'est la raison pour laquelle tout le référentiel vit dans `db.sql`.

Les tables de liaison, elles, ont leurs colonnes dans la clé primaire, donc non nulles : une référence absente y fait **échouer tout l'`INSERT`**, avec toutes les liaisons qu'il porte. `psql` affiche l'erreur puis continue avec l'instruction suivante.

### Deux codes pour la Corée

- `KOR` (« Corée ») ne sert qu'à localiser la **guerre de Corée** ;
- `ROK` (« Corée du Sud ») est la nation de conception des appareils sud-coréens (KAI…).

Une fiche sud-coréenne doit utiliser `ROK`. Les entités disparues ont aussi leur code : `CSK` (Tchécoslovaquie), `YUG` (Yougoslavie).

### Codes de constructeur

`manufacturer.code` est unique et un doublon interrompt `db.sql`, donc tout le chargement. Exemple réel : `CAC` désigne Chengdu Aerospace Corporation, le Commonwealth Aircraft Corporation australien a donc reçu `CWA`. Vérifiez qu'un code est libre avant de l'ajouter.

## Requêtes de contrôle après un ajout

```sql
-- Appareils sans constructeur, pays ou type (doit être vide)
SELECT name FROM airplanes
 WHERE id_manufacturer IS NULL OR country_id IS NULL OR type IS NULL OR id_generation IS NULL;

-- Noms en double (doit être vide)
SELECT name, count(*) FROM airplanes GROUP BY name HAVING count(*) > 1;

-- Appareils sans aucune mission
SELECT a.name FROM airplanes a
 WHERE NOT EXISTS (SELECT 1 FROM airplane_missions m WHERE m.id_airplane = a.id);

-- Photos sans attribution : une nouvelle fiche ne doit jamais y figurer
-- (la provenance des photos de certaines fiches anciennes n'est pas documentée)
SELECT name FROM airplanes WHERE image_credit IS NULL AND image_licence IS NULL;

-- Événements de la frise sans appareil (une partie est volontairement générale)
SELECT title_fr FROM timeline_events WHERE airplane_id IS NULL;
```

Pour `zz_backfill_relations.sql`, extrayez tous les noms qu'il cite (`WHERE name = '…'`, listes `a.name IN (…)`) et comparez-les à `SELECT name FROM airplanes` : un nom inexistant laisse la relation à `NULL` sans message.
