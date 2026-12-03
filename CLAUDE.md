# CLAUDE.md

Guide pour Claude (et tout contributeur) travaillant sur **FraTurk**, une petite appli web de quiz pour apprendre le turc et le français.

> Les lignes marquées `TODO(reuhreuh)` sont à compléter ou à valider.

## Le projet en bref

- Quiz de traduction FR ↔ TR par catégorie : verbes, adverbes, adjectifs, noms.
- Chaque question tire une entrée au hasard, choisit au hasard le sens (FR→TR ou TR→FR) et propose 5 réponses (1 bonne, 4 mauvaises).
- Bonne réponse : score +1 et question suivante après 300 ms. Mauvaise réponse : le score repart à 0 et la même question reste affichée.
- Le score est remis à 0 quand on change de catégorie.
- Interface entièrement en français.
- Dépôt : https://github.com/reuhreuh/fraturk
- Production : https://rr-world.net/fraturk
- Public visé : TODO(reuhreuh) (ex. francophones apprenant le turc, turcophones apprenant le français, les deux ?)

## Stack

- React 18 (composants fonctionnels + hooks, fichiers `.jsx`, JavaScript sans TypeScript)
- Vite 5 avec `@vitejs/plugin-react`, `base: "/fraturk"` dans `vite.config.js`
- Bootstrap 5.3 (CSS + bundle JS importés dans `src/main.jsx`). Pas de react-bootstrap : on écrit les classes Bootstrap directement dans le JSX.
- Pas de routeur, pas de gestion d'état globale, pas de backend : tout est statique, les données sont des JSON importés au build.
- Pas de tests, pas de linter, pas de formatter configurés pour l'instant. TODO(reuhreuh) : en ajouter ? (ex. Vitest + ESLint + Prettier)
- Version de Node utilisée : TODO(reuhreuh)

## Commandes

```bash
npm install        # installer les dépendances
npm run dev        # serveur de dev Vite (http://localhost:5173/fraturk/)
npm run build      # build de production dans dist/
npm run preview    # servir dist/ en local pour vérifier le build
npm run deploy     # build + publication de dist/ sur la branche gh-pages (voir Déploiement)
```

Avant de proposer une PR, au minimum : `npm run build` doit passer sans erreur, et vérifier le comportement dans `npm run dev`.

## Structure

```
index.html                     # point d'entrée HTML (lang="fr", titre FraTurk)
vite.config.js                 # base "/fraturk"
src/
  main.jsx                     # montage React, imports Bootstrap + index.css
  App.jsx                      # état global : score + menu actif, switch vers le quiz
  index.css                    # supprime l'outline/box-shadow des .btn
  components/
    Menu.jsx                   # navbar Bootstrap fixée en haut, une entrée par catégorie
    Footer.jsx                 # footer fixé en bas, lien vers le dépôt
    Verbs.jsx                  # quiz verbes   -> generateVerbQuestion()
    Adverbs.jsx                # quiz adverbes -> generateSimpleQuestion(adverbes)
    Adjectives.jsx             # quiz adjectifs -> generateSimpleQuestion(adjectifs)
    Nouns.jsx                  # quiz noms     -> generateSimpleQuestion(noms)
  hooks/
    useQuiz.js                 # logique commune d'un quiz (question, feedback, clic)
  logic/
    generateSimpleQuestion.js  # générateur pour les listes { fr, tr }
    generateVerbQuestion.js    # générateur pour les verbes conjugués
  data/
    noms_fr_tr.json            # ~995 entrées
    adjectifs_fr_tr.json       # ~154 entrées
    adverbes_fr_tr.json        # ~69 entrées
    verbes_fr_tr.json          # ~46 verbes conjugués
    img/logo.png               # logo (pas encore utilisé dans l'UI)
```

## Fonctionnement des quiz

### `App.jsx`

- Détient `score` et `activeMenu` (`'verbes' | 'adverbes' | 'adjectifs' | 'noms'`).
- Passe `score` et `setScore` en props à chaque composant de quiz.
- Les clés de menu sont en français, les noms de composants en anglais (`Verbs`, `Nouns`…), importés sous un alias français dans `App.jsx`.

### Hook partagé `useQuiz(generateQuestion, setScore)`

Retourne `{ question, feedback, clicked, handleAnswer }` :

- `question` : `{ text, correct, options }` produit par le générateur, `null` au premier rendu.
- `clicked` : la réponse cliquée.
- `feedback` : `'correct'` si bonne réponse, sinon la valeur de la mauvaise réponse cliquée, `null` au repos.
- `handleAnswer(answer)` : compare `answer === question.correct` (comparaison de chaînes), met à jour le score et enchaîne via `setTimeout(…, 300)`.

Toute nouvelle logique commune aux quiz doit aller dans ce hook plutôt que dans les composants.

### Composants de quiz

Les 4 composants (`Verbs`, `Adverbs`, `Adjectives`, `Nouns`) ont la même structure : un titre « Traduisez ce/cet … », le mot à traduire, la liste de boutons de réponse et le score. Couleurs des boutons :

- `btn-danger` : la mauvaise réponse cliquée
- `btn-success` : la bonne réponse cliquée
- `btn-outline-primary` : par défaut

`onMouseDown={e => e.preventDefault()}` empêche le focus de rester sur le bouton (avec `index.css`).

### Ajouter une catégorie de quiz

1. Ajouter le fichier `src/data/<categorie>_fr_tr.json` (format simple ci-dessous, ou un nouveau format + un générateur dans `src/logic/`).
2. Créer `src/components/<Categorie>.jsx` sur le modèle de `Nouns.jsx` (ou du composant partagé une fois la factorisation faite, voir Dette technique).
3. Ajouter l'entrée dans `Menu.jsx` et le `case` correspondant dans `App.jsx`.
4. Mettre à jour le README (section Contribute) et ce fichier.

## Format des données

### Listes simples (noms, adjectifs, adverbes)

Tableau d'objets `{ "fr": "...", "tr": "..." }` :

```json
[
  { "fr": "actuellement", "tr": "şu anda" },
  { "fr": "ancien / ancienne", "tr": "eski" }
]
```

Conventions :

- Trier par ordre alphabétique du français (demandé dans le README). Attention, `noms_fr_tr.json` commence par quelques entrées hors ordre (ami, avion, avocat, bus…).
- Adjectifs : forme masculine / féminine séparées par ` / ` (`"agité / agitée"`).
- Plusieurs sens possibles : TODO(reuhreuh) (préciser la convention : une entrée par sens, ou un séparateur ?)
- Articles devant les noms français : TODO(reuhreuh) (aujourd'hui pas d'article : `"voiture"`)
- Caractères turcs (ç, ğ, ı, İ, ö, ş, ü) à conserver tels quels, fichiers en UTF-8.
- Chaque liste doit contenir au moins 5 traductions distinctes dans chaque langue, sinon le générateur boucle à l'infini.

### Verbes (`verbes_fr_tr.json`)

```json
{
  "verbs": [
    {
      "fr": {
        "infinitive": "être",
        "present": {
          "firstPerson": "je suis",
          "negativeFirstPerson": "je ne suis pas",
          "secondPerson": "tu es",
          "negativeSecondPerson": "tu n'es pas",
          "thirdPerson": "il/elle est",
          "negativeThirdPerson": "il/elle n'est pas",
          "firstPersonPlural": "nous sommes",
          "negativeFirstPersonPlural": "nous ne sommes pas",
          "secondPersonPlural": "vous êtes",
          "negativeSecondPersonPlural": "vous n'êtes pas",
          "thirdPersonPlural": "ils/elles sont",
          "negativeThirdPersonPlural": "ils/elles ne sont pas"
        }
      },
      "tr": {
        "infinitive": "olmak",
        "present": { "firstPerson": "oluyorum", "...": "..." }
      }
    }
  ]
}
```

- Les 12 clés de `present` sont obligatoires dans les deux langues : `generateVerbQuestion` les tire au hasard.
- Côté turc, « present » correspond au présent continu en `-iyor` (`oluyorum`). TODO(reuhreuh) : confirmer, et dire si d'autres temps (passé `-di`, futur `-ecek`, aoriste…) sont prévus. Ajouter un temps veut dire ajouter une clé à côté de `present` et l'intégrer dans `generateVerbQuestion.js`.
- Le pronom est inclus dans la forme française (`"je suis"`), pas dans la forme turque.

### Générateurs

- `generateSimpleQuestion(data)` : 1 bonne réponse + 4 mauvaises tirées au hasard dans la même liste, puis mélange.
- `generateVerbQuestion()` : choisit un verbe et une forme ; 1 à 3 mauvaises réponses à la même forme (verbes différents) pour rendre le quiz plus difficile, le reste à une forme aléatoire.

## Conventions de code

- Composants fonctionnels, un composant par fichier, `export default`.
- Noms de fichiers/composants/variables en anglais, textes affichés en français.
- Style Bootstrap via `className` ; CSS custom minimal dans `src/index.css`.
- Indentation 2 espaces. Pas de formatter configuré.
- Garder les changements petits et ciblés : une PR = un sujet.
- TODO(reuhreuh) : autres conventions (langue des commentaires et des messages de commit, etc.)

## Workflow Git

- Branche principale : `master`.
- Une branche par changement, préfixée selon le type : `bugfix/<sujet>` pour les corrections (ex. `bugfix/unselect-button`). TODO(reuhreuh) : préfixe pour les nouveautés (`feature/…` ?) et pour l'ajout de vocabulaire (`data/…` ?).
- Ouvrir une Pull Request vers `master`, merge après relecture par reuhreuh.
- Format des messages de commit : TODO(reuhreuh)
- Claude ne commit, ne push et n'ouvre de PR qu'avec l'accord explicite de reuhreuh.

## Déploiement

- Production : https://rr-world.net/fraturk (servi sous le sous-chemin `/fraturk`, d'où `base: "/fraturk"` dans `vite.config.js`). Ne pas changer `base` sans adapter l'hébergement.
- `npm run deploy` publie `dist/` sur la branche `gh-pages` (paquet `gh-pages`).
- Comment le site arrive sur rr-world.net : TODO(reuhreuh) (GitHub Pages avec domaine personnalisé ? copie manuelle de `dist/` sur un serveur ? CI ?)
- Le champ `homepage` de `package.json` vaut `https//reuhreuh.github.io/fraturk/` (il manque `:`) et ne correspond pas à l'URL de production. TODO(reuhreuh) : à corriger ou supprimer.
- Vérification après déploiement : TODO(reuhreuh)

## Dette technique et bugs connus

- **Boutons de réponse qui restent actifs** : correctif en cours dans la PR #2 (branche `bugfix/unselect-button`). Vérifier son état avant de toucher aux boutons ou à `useQuiz`.
- **Bloc de boutons dupliqué** : le JSX des réponses (et le titre + score) est copié dans les 4 composants de quiz. À factoriser dans un composant partagé (ex. `QuizView` avec props `title`, `question`, `feedback`, `clicked`, `onAnswer`, `score`). Toute modification de ces boutons doit aujourd'hui être faite 4 fois.
- **Réponses en double possibles** : `generateSimpleQuestion` vérifie `wrong !== correct` (comparaison d'objets) et pas que la valeur diffère de la bonne réponse. Or plusieurs entrées partagent la même traduction (environ 57 doublons côté turc dans les noms, 11 dans les adjectifs, 8 dans les adverbes). La bonne réponse peut donc apparaître deux fois, et un des deux boutons est compté comme faux… alors qu'il affiche la même chaîne. Corriger en comparant les valeurs (`wrongAnswer !== correctAnswer`) comme le fait déjà `generateVerbQuestion`.
- **Ambiguïté de sens** : un mot turc peut avoir plusieurs traductions françaises dans la liste (et inversement) ; une mauvaise réponse peut être une traduction valable. À traiter en excluant des mauvaises réponses toutes les traductions du mot posé.
- **Boucle infinie possible** dans les deux générateurs si les données ne contiennent pas assez de valeurs distinctes.
- **Clés React** : les boutons utilisent l'index comme `key` ; préférer la valeur une fois les doublons supprimés.
- **Clics pendant le délai de 300 ms** : rien n'empêche de cliquer à nouveau avant la question suivante (risque de double incrément du score). À vérifier avec la PR #2.
- **Mélange biaisé** : `sort(() => 0.5 - Math.random())` ; un Fisher-Yates serait plus uniforme.
- **Imports inutilisés** : `useEffect`, `useState` importés dans les composants de quiz sans être utilisés.
- **Texte de chargement incohérent** : « Loading... » dans certains composants, « Chargement... » dans `Verbs.jsx`.
- **Dépendances** : `boostrap` (faute de frappe, paquet sans rapport) à supprimer de `package.json` ; `gh-pages` devrait être en `devDependencies`.
- `src/data/img/logo.png` n'est pas utilisé.

## Évolutions envisagées

TODO(reuhreuh) : lister les prochaines évolutions et leur priorité. Pistes possibles :

- Choix du sens de traduction (FR→TR, TR→FR ou mélangé)
- Meilleur score / historique sauvegardé (localStorage)
- Nouvelles catégories (expressions, nombres, couleurs…) ou nouveaux temps verbaux
- Mode révision des mots ratés
- Prononciation (synthèse vocale)
- Tests unitaires des générateurs
