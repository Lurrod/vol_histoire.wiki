# Vol d'Histoire

**Vol d'Histoire** est une encyclopédie web de l'aviation militaire, de 1945 à aujourd'hui. Le site est en ligne sur <https://vol-histoire.titouan-borde.com>.

Il propose un hangar filtrable (nation, génération, type, conflit, mission, recherche plein texte), une fiche détaillée par appareil (caractéristiques, motorisation, production, filiation, récit bilingue, photo créditée), une page par conflit, une frise chronologique, un comparateur partageable et, pour les membres, des favoris.

## Le catalogue en chiffres

Comptés dans `backend/db_backup/` (version 4.14.1) :

| Élément | Nombre |
|---|---|
| Fiches d'appareils | 434 (un fichier SQL par appareil) |
| Nations de conception représentées | 33 |
| Pays au référentiel | 42 (nations de conception et pays des conflits) |
| Conflits | 61 |
| Constructeurs | 111 |
| Événements de la frise chronologique | 54 |

Chaque fiche est rédigée en français et en anglais.

## Principes techniques

- **Pas de framework front** : HTML, CSS et JavaScript natifs. Les scripts sont regroupés par page avec esbuild.
- **Backend Node.js + Express en CommonJS** (`require` / `module.exports`), jamais d'ESM.
- **SQL brut et paramétré** avec `pg` : pas d'ORM, aucune valeur concaténée dans une requête.
- **Sécurité par défaut** : CSP à nonce, en-têtes stricts, limitation de débit, sessions révocables.
- **Le code fait foi** : chaque fiche, chaque élément du référentiel et chaque migration est versionné dans le dépôt.

## Sommaire

- [[Architecture|Architecture]] : stack, arborescence, chemin d'une requête, rendu serveur.
- [[Installation locale|Installation-locale]] : prérequis, base de données, lancement, build.
- [[Base de données|Base-de-donnees]] : tables, conventions, migrations, pièges.
- [[Ajouter une fiche|Ajouter-une-fiche]] : procédure complète pour un nouvel appareil.
- [[Tests et qualité|Tests-et-qualite]] : Jest, Playwright, ESLint, intégration continue.
- [[API|API]] : groupes d'endpoints, authentification, filtres.
- [[Sécurité|Securite]] : mesures en place et signalement d'une faille.
- [[Déploiement et release|Deploiement-et-release]] : checklist de version, pipeline, retour arrière.
- [[Contribuer|Contribuer]] : tickets, sources, conventions de code.
