# Contribuer

Les contributions passent par les tickets GitHub (signalements, corrections, propositions) et, pour le code, par des pull requests vers `main`.

## Ouvrir un ticket

Les tickets se créent à partir de modèles (onglet **Issues**, puis **New issue**) :

| Modèle | Pour |
|---|---|
| **Bug sur le site** | Une page, un bouton ou un affichage qui ne fonctionne pas : adresse de la page, étapes pour reproduire, comportement attendu, navigateur, langue. |
| **Erreur dans une fiche** | Une caractéristique, une date, un récit ou un rattachement inexact. |
| **Proposer un appareil** | Un aéronef militaire (depuis 1945) qui n'a pas encore de fiche. Vérifiez d'abord dans le [hangar](https://vol-histoire.titouan-borde.com/hangar) qu'il n'existe pas sous un autre nom. |
| **Photo et droits d'auteur** | Crédit ou licence inexacts, photo du mauvais appareil, demande de retrait par l'auteur. |
| **Suggestion d'amélioration** | Une idée de fonctionnalité ou d'amélioration. |

Les tickets vierges sont désactivés. Deux sujets ne doivent **jamais** faire l'objet d'un ticket public :

- **une faille de sécurité** : signalement privé, voir [[Sécurité|Securite]] ;
- **une question personnelle, une demande liée à votre compte ou à vos données (RGPD)** : formulaire de contact du site, <https://vol-histoire.titouan-borde.com/contact>.

Dans un ticket, masquez toute information personnelle (adresse email, nom) sur les captures d'écran.

## Sources exigées

L'exactitude historique passe avant tout : **une correction factuelle n'est appliquée que si elle s'appuie sur une source vérifiable**, avec un lien ou une référence précise (titre, auteur, page). Il en va de même pour une proposition d'appareil.

Quelques règles éditoriales à connaître :

- un appareil n'est rattaché à un conflit que si sa propre fiche raconte cet engagement ;
- une valeur inconnue reste vide plutôt qu'estimée ;
- une photo n'est publiée que sous licence libre (domaine public, CC0, CC BY, CC BY-SA), avec son auteur et sa licence, après avoir été regardée en entier (pas de filigrane, pas de sujet tronqué, pas de mauvais appareil).

La procédure complète est dans [[Ajouter une fiche|Ajouter-une-fiche]].

## Conventions de code

**Général**

- 2 espaces d'indentation, fins de ligne LF, UTF-8 (`.editorconfig`).
- Guillemets simples en JavaScript.
- **Identifiants en anglais, commentaires et messages en français** (messages d'erreur de l'API compris).
- Pas de TypeScript, pas d'ORM, pas de framework front.
- Fonctions courtes, fichiers cohérents ; erreurs traitées explicitement, jamais avalées en silence.

**Backend**

- **CommonJS uniquement** : `require` / `module.exports`, jamais `import`.
- Le SQL vit dans `backend/repositories/`, en requêtes **paramétrées** (`$1, $2…`), jamais concaténées.
- Validation des entrées à la frontière (`backend/validators.js`).
- Toute modification de table se reporte dans `backend/db_backup/db.sql` et dans une migration rejouable (voir [[Base de données|Base-de-donnees]]).
- Aucun secret dans le code : tout passe par `backend/.env`.
- Les en-têtes de sécurité de `backend/app.js` ne se retirent pas.

**Frontend**

- Un point d'entrée court par page, des modules par page sous `VH.<page>`, un nouveau module s'ajoute à son bundle dans `scripts/build-js.js`.
- **`escapeHtml()` avant toute insertion dans le DOM** ; `safeSetHTML()` (DOMPurify) pour du HTML.
- **Pas de style en ligne** : la CSP interdit les attributs `style="…"` (`style-src-attr 'none'`). Utilisez des classes CSS ; pour une valeur calculée à l'exécution, passez par `element.style.setProperty()`.
- **Icônes** : `icons.js` remplace chaque `<i class="fa-x">` par `<svg class="icon icon-x">` en retirant les classes `fa-*`. Les règles CSS s'écrivent donc en `.icon` / `.icon-x`, jamais en `.fa-x` ni sur `i`. Pour changer une icône dynamiquement, insérez un nouveau `<i>` plutôt que de modifier les classes de l'existant. Une nouvelle icône s'ajoute à `ICONS_RAW` dans `scripts/build-icons.py`, puis `python scripts/build-icons.py`.
- Toute classe qui impose un `display` doit avoir sa règle `[hidden] { display: none }`.
- Textes visibles traduits dans `frontend/locales/fr.json` **et** `en.json`.
- Accessibilité : contrôles atteignables au clavier, `aria-*` cohérents, contrastes via les tokens de `css/tokens.css`.
- Après modification d'un JS ou d'un CSS source : `npm run build`, et committez les fichiers générés.

## Commits

Format des commits conventionnels :

```
<type>: <description>

<corps facultatif>
```

Types utilisés : `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`. Exemples tirés de l'historique :

```
feat: V4.13.0 — exploration par conflit et par mission, recherche par début de mot
fix: V4.12.1 — page de connexion, retour à la connexion bloqué et champs restylés
chore: modèles de tickets et politique de sécurité
```

## Pull requests

1. Créez une branche depuis `main` (`fix/…`, `feat/…`).
2. Lancez localement ce que la CI vérifiera : `npm run lint`, `npm run build`, `cd backend && npm test`, `cd frontend && npx jest`, et les specs Playwright concernées (voir [[Tests et qualité|Tests-et-qualite]]).
3. Ouvrez la pull request **vers `main`** en décrivant le changement et la façon de le vérifier.
4. La fusion exige que les checks `quality`, `test`, `e2e` et `load` soient verts et que la branche soit à jour avec `main`.
