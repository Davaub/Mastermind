# Code secret

Code secret est un jeu individuel de déduction inspiré du Mastermind : il faut retrouver quatre couleurs en dix essais maximum. Ce projet est réalisé à la HEG Genève avec l’aide de Codex pour le développement, les vérifications et la documentation.

**[Jouer en ligne](https://davaub.github.io/Mastermind/)** · **[Consulter le dépôt GitHub](https://github.com/Davaub/Mastermind)**

## Informations importantes 

Le jeu publié comprend les propositions modifiables, les indices, l’historique, les règles et la nouvelle partie. 
L’API commune 0.2 utilise la même partie que l’interface. 

Le jeu ne nécessite ni compte ni serveur applicatif et ne collecte aucune donnée personnelle. Il n’intègre ni paiement, classement en ligne, service d’IA ou clé API. Le hors-ligne et les mises à jour en arrière-plan ne sont pas développés.

| Fichier | Rôle |
| --- | --- |
| `index.html`, `style.css` | Contenu et apparence de la page. |
| `jeu.js` | Règles, état de la partie et calcul des indices. |
| `interface.js`, `api-test.js` | Interactions et affichage ; adaptation au contrat de test commun. |
| `manifest.webmanifest`, `installation.js`, `images/` | Description de l’application installable, guide et bouton d’installation, icônes et QR code. |
| `jeu.test.mjs`, `api-test.test.mjs` | Tests automatiques des règles et de l’API avec le moteur réel. |
| `serveur.mjs`, `lancer-jeu.cmd` | Prévisualisation locale ; seuls les fichiers du jeu sont servis. |
| `AGENTS.md`, `doc/`, `.gitignore` | Consignes, sources et exclusions des fichiers privés ou propres à la machine.

## Jouer et comprendre les règles

Choisir une couleur dans chacun des quatre emplacements, modifier les choix si nécessaire, puis cliquer sur **« Valider la proposition »**. L’historique conserve les propositions et leurs indices. **« Nouvelle partie »** permet de recommencer.

Les règles suivent l’annexe officielle **`code-couleurs-1.0`**, page 4 du [sujet du projet](<doc/Projet — Code secret en couleurs, inspiré du Mastermind.pdf>) :

- Le secret contient quatre couleurs parmi `rouge`, `bleu`, `vert`, `jaune`, `orange` et `violet`. Les répétitions sont autorisées et l’ordre compte. Il reste fixe et caché pendant la partie.
- Une proposition doit contenir exactement quatre couleurs autorisées. Un refus est expliqué, sans changer le compteur, l’historique ou les indices précédents. Une proposition valide consomme un essai.
- Les indices comptent les couleurs **bien placées**, puis les couleurs **présentes mais mal placées**, parmi les occurrences restantes. Chaque occurrence compte une seule fois ; les positions concernées ne sont pas révélées.
- Quatre couleurs bien placées donnent la victoire, même au dixième essai. Dix propositions incorrectes donnent la défaite. Après la fin, les propositions ne changent plus la partie et les résultats restent consultables.
- Une nouvelle partie effectue un nouveau tirage et remet les choix, le compteur, l’historique et les indices à zéro. Le hasard peut produire à nouveau le même secret.

**Exemple officiel :** pour le secret rouge, rouge, bleu, vert, proposer quatre rouges donne **2 bien placées et 0 mal placée**. Les deux rouges du secret sont déjà comptés aux deux premières positions ; aucun ne reste pour les deux autres rouges proposés.

**Ajout du 12 décembre :** après une défaite dans le jeu normal, le code est affiché avec le nom des couleurs. Une nouvelle partie le masque à nouveau. En mode test commun (`?test=1`), il reste masqué, conformément au contrat de l’API. Ce choix d’affichage est expliqué dans les suites données au retour de la camarade.

Chaque couleur est accompagnée de son nom pour pouvoir l’identifier autrement que par son apparence.

### Choix de conception

#### Jouer au clavier

Pour passer d’une commande à la suivante, utilisez **Tab**. **Maj+Tab** permet de revenir en arrière et **Entrée** d’activer un bouton ou un lien. Pour choisir une couleur sans ouvrir la liste, utilisez les flèches : **Bas** ou **Droite** pour avancer, **Haut** ou **Gauche** pour reculer. Après Violet, le parcours reprend à Rouge ; dans l’autre sens, Rouge est suivi de Violet. Depuis un emplacement vide, avancer sélectionne Rouge et reculer sélectionne Violet.

Si la partie continue, une validation au clavier ramène au premier emplacement pour préparer l’essai suivant. Si la proposition est incomplète, la sélection revient au premier emplacement encore vide. Ce retour est également prévu après une nouvelle partie lancée au clavier. Après une victoire ou une défaite, la sélection rejoint « Nouvelle partie ». Avec la souris ou l’écran tactile, vous choisissez vous-même l’emplacement à modifier.

Les liens **« Aller à la proposition »** et **« Revenir à la proposition »** deviennent visibles lorsque vous les atteignez avec Tab. Ils facilitent le retour aux couleurs à choisir. Une fois la partie terminée, **« Revenir à la proposition »** conduit au bouton **« Nouvelle partie »**. Vous pouvez continuer à utiliser Tab pour quitter le jeu et rejoindre les commandes du navigateur.

## Lancer les fichiers sur son ordinateur

Le lien public permet de jouer. Le jeu peut également être lancé en local depuis les fichiers du projet sous Windows :

1. Dans le dossier du projet, lancer `lancer-jeu.cmd` et garder sa fenêtre ouverte.
2. Ouvrir [le jeu local](http://127.0.0.1:8000/).
3. Fermer la fenêtre ou utiliser Ctrl+C pour arrêter. Relancer le fichier pour rejouer à cette adresse.

Le lancement local nécessite **Node.js**, qui exécute JavaScript hors du navigateur. Si `node --version` fonctionne, vous pouvez aussi lancer `node serveur.mjs` dans un terminal ouvert dans le dossier du projet.

Sur l’ordinateur du projet, `.node-local` peut indiquer au lanceur où trouver le Node.js fourni avec Codex. Ce fichier reste hors de Git et n’est pas fourni avec le dépôt ; son chemin peut devoir être actualisé après une mise à jour. L’installation indépendante de Node.js n’a pas été vérifiée.

L’adresse `127.0.0.1` désigne cet ordinateur et fonctionne seulement pendant le lancement local. Le téléphone utilise le lien public.

## Travail de l’étudiant et choix avec Codex

**Rôle de l’étudiant :**
L'étudiant a défini le besoin : un jeu en français, simple, utilisable sur ordinateur et téléphone, développé par petites étapes. Il a essayé les versions locales et publiques, signalé les difficultés au clavier et sur iPhone, puis validé les adaptations. Il a aussi demandé l’installation comme application Web et choisi une icône représentant quatre pastilles.

**Travail confié à Codex :**
Codex a proposé l’organisation technique, développé le jeu et l’API, préparé les tests et la documentation. Ses contrôles sont distingués des essais réels de l’étudiant. Les choix importants et les publications restent soumis à la décision de l’étudiant.

Choix techniques proposés par Codex et validés par l’étudiant :

- **HTML, CSS et JavaScript natifs**, sans dépendance ajoutée : ils conviennent au niveau du projet et à l’hébergement statique sur GitHub Pages. HTML structure la page, CSS son apparence et JavaScript ses interactions.
- **Un moteur séparé de l’affichage** : `jeu.js` applique les règles et conserve la partie. L’interface et l’API passent par les mêmes actions, avec le même secret et le même historique. Les règles peuvent ainsi être vérifiées sans cliquer dans la page.

Décisions prises par l’étudiant :

- **Des adaptations guidées par les essais de l’étudiant.** Les essais au clavier ont fait apparaître deux difficultés : il fallait inverser le sens des flèches après la dernière couleur, et revenir à la proposition demandait de nombreux déplacements. L’étudiant a validé un parcours des couleurs en boucle et l’ajout d’un lien de retour. Codex a réalisé ces adaptations. Le retour automatique vers le premier emplacement a ensuite été réservé au clavier pour éviter qu’une liste s’ouvre involontairement sur Safari après un toucher sur un bouton.

## Utiliser l’API commune 0.2

Ouvrir le [mode test public](https://davaub.github.io/Mastermind/?test=1), ou le [mode test local](http://127.0.0.1:8000/?test=1) après lancement. La partie attend son démarrage. Sans le paramètre `test=1`, le jeu démarre normalement et les fonctions de test ne sont pas accessibles.

Dans Firefox sur Windows, **Ctrl+Maj+K** ouvre la console JavaScript, qui permet d’envoyer des instructions à la page :

```js
const api = window.codeSecretTest;
api.getConfig();
await api.startGame({ secret: ['rouge', 'rouge', 'bleu', 'vert'] });
await api.submitGuess(['rouge', 'rouge', 'rouge', 'rouge']);
api.getState();
```

Cet exemple a donné **un essai, 2 bien placées et 0 mal placée**, dans l’API et à l’écran. `await` attend la fin d’une action.

- `getConfig()` lit les règles fixes.
- `getState()` lit l’état de la partie.
- `startGame()` démarre ou recommence une partie ; sans secret imposé, il effectue un tirage aléatoire.
- `submitGuess()` envoie une proposition à la même partie que l’interface.

Le secret imposé sert aux tests et n’est pas renvoyé dans les résultats.

Les états `not-started`, `playing`, `won` et `lost` signifient « à démarrer », « en cours », « gagnée » et « perdue ». Un refus de proposition renseigne `lastError` sans consommer d’essai. Un démarrage invalide signale une erreur et conserve la partie, l’erreur précédente et l’affichage. Les formats détaillés figurent dans le [contrat officiel 0.2](<doc/API commune de test — Code secret en couleurs.pdf>).

## Vérifications des règles et de l’API

Les versions connues sont indiquées avec les résultats des essais. Les références comme `fe19d1e` permettent de retrouver dans l’historique Git les fichiers utilisés à ce moment-là.

### Lien entre les vérifications et la version finale

Au moment du contrôle du 12 décembre, le [tag `final`](https://github.com/Davaub/Mastermind/tree/final) désignait `8a660c9`. La comparaison Git confirme que les fichiers du jeu sont identiques à ceux de `7203b3a` et `78cc5d7` ; seules les révisions du README ont changé. Les essais suivants portent donc sur le même code que cette version finale :

| Vérification | Version et environnement réellement testés | Résultat conservé |
| --- | --- | --- |
| API 0.2 et interface sur le site public. | `7203b3a`, le 12 décembre, avec Edge 158.0.4370.61 sous Windows, par Codex. | Les 12 contrôles publics ont réussi ; les résultats détaillés figurent dans « Améliorations et vérifications ». |
| Utilisation tactile sur le site public. | `78cc5d7`, le 12 décembre, avec un iPhone 16 et Safari, par l’étudiant. | Les cinq étapes ont réussi, avec les noms des couleurs révélées lisibles et aucune difficulté signalée. |

Le 12 décembre, Codex a aussi comparé les cinq fichiers publics `index.html`, `style.css`, `interface.js`, `jeu.js` et `api-test.js` avec `8a660c9` : tous répondaient HTTP 200 et avaient un contenu identique. Cette comparaison rattache les essais à la version finale ; elle ne constitue pas une nouvelle exécution des parcours API ou iPhone.

### Parcours Tab dans Firefox après le rapport J1

Le rapport J1 du 1er décembre signalait, pour K01 dans Firefox à 1280 × 900, un retour à une commande déjà visitée avant d’atteindre celle recherchée. Le 12 décembre, l’étudiant a refait le parcours sur le **site public, avec Firefox sous Windows**, version de référence `8a660c9`.

**Attendu :** atteindre les quatre positions puis « Valider la proposition » avec Tab, choisir les couleurs et enregistrer une proposition complète. **Observé :** Tab a bien parcouru les quatre positions puis le bouton ; la proposition a ajouté un essai. Le focus est revenu à la première position après la validation, comme prévu pour préparer l’essai suivant.

**Statut : réussi selon l’étudiant ; l’écart K01 n’a pas été reproduit dans ce parcours.** Les versions de Windows et de Firefox et la taille de la fenêtre n’ont pas été précisées. Le contrôle direct de Firefox par Codex a été bloqué par son outil de contrôle de Windows. La cause du constat automatisé du 1er décembre reste indéterminée ; le code n’a pas été modifié lors de cette vérification.

### Contrôles de Codex

Les 47 tests automatiques du moteur et de l’API ont encore réussi le 12 décembre. Les contrôles de cette dernière version sont décrits dans la partie « Améliorations et vérifications ». Le volet ci-dessous conserve les résultats antérieurs et la commande permettant de relancer les tests.

<details>
<summary>Consulter les contrôles de Codex de novembre et la commande des tests</summary>

Le **17 novembre 2026**, sous Windows avec Node.js 24.22.3, les **47 tests automatiques ont réussi sans échec** : 29 pour le moteur et 18 pour l’API. Ils ont été relancés avec succès le 25 novembre après l’ajout de l’installation. Pour les relancer, depuis la racine du projet avec Node.js accessible :

```text
node --test --test-reporter=spec jeu.test.mjs api-test.test.mjs
```

Les données et résultats attendus restent dans [jeu.test.mjs](jeu.test.mjs) et [api-test.test.mjs](api-test.test.mjs).

| Comportement vérifié | Attendu | Observé et statut |
| --- | --- | --- |
| Proposition incomplète ou interdite, avant/après un essai valide. | Refus sans modifier compteur, historique ou indices. | Données conservées. **Réussi.** |
| Proposition valide et couleurs répétées. | Un essai ajouté ; quatre rouges contre rouge, rouge, bleu, vert donnent 2 bien placées et 0 mal placée. | Compteur, historique et indices conformes. **Réussi.** |
| Victoire au dixième essai, défaite à dix essais et proposition après la fin. | Victoire au dixième ; défaite après dix erreurs ; partie ensuite inchangée. | États et historiques attendus. **Réussi.** |
| Nouvelle partie en cours de jeu, après victoire ou défaite. | Nouveau tirage, remise à zéro et possibilité de rejouer. | Réinitialisation et essai suivant conformes. **Réussi.** |
| Contrat API, dont les neuf exemples officiels T01 à T09. | Bons indices, états et codes de refus, dans l’ordre de priorité prévu. | Résultats attendus obtenus. **Réussi.** |
| Démarrage invalide et protection des données. | Refus sans changement ; modifier une entrée ou une réponse ne réécrit pas la partie ; aucun secret renvoyé dans l’état. | Conservation et indépendance constatées. **Réussi.** |

**17 contrôles locaux dans le navigateur intégré de Codex ont aussi réussi le 17 novembre**, sous le chemin `/Mastermind/`. Ils comparaient l’API et l’écran : exemples officiels, compteur, historique, indices, refus, fins de partie, redémarrages et boutons. Le rechargement rétablissait l’attente en mode test ; l’API était absente sans `test=1`, notamment avec `test=0`. Aucun message d’erreur ou d’avertissement du jeu n’a été relevé.

Le 21 novembre, les cinq fichiers publics correspondaient à `cdb1b49`. L’outil de Codex avait bloqué le parcours Firefox public ; les essais fonctionnels de cette étape sont donc ceux de l’étudiant ci-dessous. Des contrôles publics dans Edge ont ensuite réussi le 25 novembre, comme décrit dans la partie installation.

</details>

### Essais réalisés par l’étudiant

Ces résultats reprennent les retours de l’étudiant, sans nouvel essai de Codex lors de leur rédaction. Les versions exactes de Windows, Firefox, iOS et Safari ne sont pas connues. Les essais des améliorations du 12 décembre figurent plus bas. Le [README sauvegardé dans `04b1e42`](https://github.com/Davaub/Mastermind/blob/04b1e42/README.md) conserve les parcours et mesures détaillés avant cette synthèse.

<details>
<summary>Lire la synthèse des essais de l’étudiant réalisés </summary>

#### Premiers essais et utilisation au clavier

Les premiers essais concernaient `v0.1.0` corrigée ; le parcours clavier concernait `641a89c`. Les résultats ci-dessous sont ceux rapportés par l’étudiant.

| Comportement vérifié | Attendu | Observé et statut |
| --- | --- | --- |
| Ouvrir le jeu. | Le jeu se lance et permet de commencer. | Lancement confirmé. **Réussi.** |
| Valider une proposition de trois couleurs. | Refus expliqué, sans essai consommé. | Refus et compteur conformes. **Réussi.** |
| Valider une proposition complète. | La proposition est enregistrée avec ses indices. | Enregistrement et indices confirmés. **Réussi.** |
| Lancer une nouvelle partie. | La partie est réinitialisée et le joueur peut recommencer. | Nouvelle partie confirmée. **Réussi.** |
| Utiliser Tab, les flèches et Entrée. | Parcourir les commandes, choisir les couleurs, valider et recommencer au clavier. | Commandes fonctionnelles, avec deux gênes signalées ci-dessous. |

L’étudiant a trouvé les informations claires. Au clavier, les flèches s’arrêtaient à la dernière couleur et Tab finissait par quitter le jeu. Ces gênes ont conduit au parcours des couleurs en boucle et au lien de retour.

**Limites :** le navigateur et la méthode de lancement du premier parcours n’ont pas été précisés. Cet essai initial ne vérifiait pas encore les adaptations du clavier.

#### API et boutons du jeu en local

Sur **Windows avec Firefox**, à `http://127.0.0.1:8000/?test=1`, les huit étapes du 17 novembre, à partir de `f8600ed` avant sauvegarde, puis les cinq étapes du 21 novembre sur `e0a9b55` ont réussi selon l’étudiant.

Le parcours devait confirmer la configuration commune, puis les indices avec le secret rouge, rouge, bleu, vert : quatre rouges donnent **2 bien placées, 0 mal placée et un essai**. Une proposition incomplète devait être refusée sans essai supplémentaire ; le code exact devait gagner au deuxième essai ; « Nouvelle partie » devait remettre compteur, historique et erreur à zéro. Ces résultats ont été obtenus. Le second parcours a confirmé que les boutons et `getState()` décrivaient la même partie, avec la validation bloquée après la victoire. Ces essais concernaient uniquement le lancement local.

#### Jeu publié sur iPhone 16 avec Safari

Sur le site public `fe19d1e`, l’étudiant a confirmé les cinq étapes : lire les règles et les noms des couleurs, faire refuser trois couleurs sans essai consommé, modifier puis valider quatre couleurs, consulter l’historique et recommencer. Les résultats correspondaient aux attendus, sans difficulté ni ouverture involontaire de liste après un toucher sur un bouton. L’API et les fins au dixième essai n’étaient pas testées dans ce parcours tactile.

#### API sur le site public avec Firefox

Sur **Windows avec Firefox**, version `fe19d1e`, les sept étapes ont réussi sans différence entre l’API et l’écran. L’API était absente à l’adresse normale ; avec `?test=1`, elle annonçait la version 0.2 et les règles communes, en attente de démarrage.

Avec le secret rouge, rouge, bleu, vert, proposer rouge, bleu, rouge, vert devait donner **2 bien placées, 2 mal placées et un essai**. Trois couleurs devaient donner `invalid-length` sans modifier la partie ; le code exact devait gagner au deuxième essai ; envoyer ensuite `null` devait donner `game-finished`. Ces résultats ont été obtenus, ainsi que le redémarrage et l’enregistrement dans l’API d’une proposition saisie avec les boutons.

#### Victoire au dixième essai et défaite sur le site public

Dans le même environnement et sur `fe19d1e`, les huit étapes avec un secret de quatre rouges ont réussi. Neuf propositions de quatre bleus devaient laisser la partie en cours, avec neuf résultats à 0/0. Une proposition d’un seul rouge devait être refusée sans consommer le dernier essai ; quatre rouges devaient ensuite gagner au dixième. Ces résultats ont été confirmés.

Après redémarrage, dix propositions de quatre bleus ont bien donné une défaite à dix essais. Proposer ensuite le bon code a donné `game-finished`, sans changer les résultats. Une nouvelle partie a rétabli zéro essai, un historique vide et aucune erreur. Ce parcours n’a pas été rejoué sur iPhone.

#### Lien de retour après une victoire — 17 novembre

Sur un ordinateur avec Firefox, sur le site public, l’étudiant a atteint « Revenir à la proposition » avec Tab. Le lien devait rejoindre « Nouvelle partie » et permettre de rejouer : **résultat confirmé**. Le système et la version du jeu n’ont pas été précisés.

</details>

### Corrections : avant et après

**Lancement sous Windows.** Le 12 novembre, `node --version` n’était pas reconnu et le serveur local était arrêté. Le README décrivait un lancement uniquement vérifié dans Codex. L’ajout de `lancer-jeu.cmd`, avec un chemin local de secours, a permis le redémarrage depuis un autre dossier ; l’étudiant a confirmé la reprise. Un second lancement signalait le port 8000 occupé sans arrêter le premier serveur. Correctif : `641a89c`.

Le 21 novembre, `.node-local` désignait à nouveau un chemin devenu absent après une mise à jour de Codex. Son actualisation a permis le lancement avec Node.js 24.22.3 et le chargement des cinq ressources ; l’étudiant a confirmé le redémarrage et son parcours local. Le double-clic n’a pas été isolé comme test, ni le lancement sur un autre ordinateur.

**Aperçus des couleurs gris.** Le 11 novembre, dans une fenêtre de 320 pixels de large, choisir rouge, bleu, vert et jaune laissait quatre disques gris : `rgb(233,236,227)` au lieu des couleurs choisies. Les règles CSS des couleurs ont été déplacées après celle du fond neutre. Le même essai a ensuite donné les bonnes couleurs, dont `rgb(200,79,79)` pour le rouge. Les six couleurs et le retour au point d’interrogation après réinitialisation ont été contrôlés. **Réussi ; correction incluse dans `v0.1.0`.**

**Ouverture involontaire d’une liste sur Safari.** Sur iPhone 16 avec Safari, toucher « Valider la proposition » ou « Nouvelle partie » ouvrait une liste de couleurs sur `6f39809`. Le retour systématique vers le premier emplacement a été retenu comme cause probable, sans reproduction du menu iOS par Codex. Le correctif `a299db8` réserve ce retour au clavier. Les contrôles sur ordinateur ont confirmé le maintien sur le bouton après un clic et le retour au clavier ; l’étudiant a ensuite confirmé la résolution sur iPhone, sur `c43d997`. **Réussi selon son retour**, puis recontrôlé dans le parcours tactile du 21 novembre.

## Installation facultative et QR code

Une **PWA** est une application Web que les navigateurs compatibles peuvent ajouter à l’écran d’accueil ou aux applications de l’ordinateur. Code secret utilise l’icône aux quatre pastilles sur fond vert, validée par l’étudiant. Le lien **« Installer le jeu sur mon appareil »** ouvre un guide dans le jeu ; un bouton apparaît si le navigateur fournit une invitation d’installation.

Sur iPhone, le guide indique **Safari → Partager → Sur l’écran d’accueil → Ajouter**, avec « Ouvrir comme app web » activé si l’option apparaît. Sur Android ou ordinateur, utiliser la commande d’installation de Chrome ou Edge ; Safari récent sur Mac propose « Ajouter au Dock ».

Le [QR code en PNG](images/qr-code.png) et sa [version SVG pour l’impression](images/qr-code.svg) pointent vers [le jeu public et son guide](https://davaub.github.io/Mastermind/#installer). Une connexion Internet reste nécessaire pour ouvrir le jeu ; une nouvelle ouverture ou un rechargement ne conserve pas la partie précédente.

### Vérifications techniques de l’installation

<details>
<summary>Consulter les contrôles techniques de l’installation et du QR code</summary>

Sous **Windows, Node.js 24.22.3 et Edge 158.0.4370.33 sans interface visible**, les **14 contrôles locaux ont réussi**. Les fichiers d’installation et les icônes devaient être reconnus, le guide rester lisible de 320 à 1280 pixels et le QR code pouvoir être décodé : résultats obtenus. Les invitations d’installation acceptées, annulées ou en erreur ont été simulées sans modifier la partie ; aucune application n’était réellement installée par ces simulations.

Après publication de `ec34c10`, les treize fichiers publics répondaient HTTP 200 et correspondaient à Git. Le QR code a été décodé et **cinq groupes de contrôles publics dans Edge ont réussi**, dont le guide, les fichiers d’installation, la correspondance API/écran et la nouvelle partie. Ces contrôles ne remplacent pas une installation réelle ni un scan avec l’appareil photo.

</details>

### Installation sur iPhone

Sur **iPhone 16 avec Safari**, version publique `ec34c10`, le premier ajout à l’écran d’accueil affichait une mauvaise icône. Codex a vérifié que le PNG public était conforme. L’étudiant l’a ouvert directement, puis a refait l’ajout depuis `?verification=20261208#installer` : l’icône aux quatre pastilles est alors apparue. Aucun code ni image n’a changé ; une ancienne image conservée par Safari reste une hypothèse, pas une cause établie.

Le parcours de trois étapes devait permettre d’ouvrir le jeu depuis cette icône. Une proposition incomplète devait être refusée sans modifier le compteur ni l’historique ; une proposition complète devait ajouter un essai avec ses indices. « Nouvelle partie » devait effacer les choix et l’historique, remettre le compteur à zéro et permettre de rejouer. **L’étudiant a confirmé tous ces résultats.**

Les versions d’iOS et de Safari ne sont pas connues. Ce parcours ne vérifiait ni le scan du QR avec l’appareil photo, ni les fins au dixième essai dans l’application installée.

### Installation sur Windows avec Edge

Sur **Windows avec Microsoft Edge**, depuis le site public `ec34c10`, l’étudiant a confirmé les **sept étapes d’installation et d’utilisation**. Le nom « Code secret », l’icône aux quatre pastilles et la réouverture depuis le menu Démarrer dans une fenêtre dédiée correspondaient aux attendus.

Trois couleurs devaient être refusées sans essai ni historique ajouté. Une proposition de quatre couleurs devait ajouter un essai avec ses indices. « Nouvelle partie » devait effacer les choix et l’historique, remettre le compteur à zéro et permettre de rejouer. **Ces résultats ont été obtenus selon l’étudiant.**

Les versions de Windows et d’Edge ne sont pas connues. L’installation avec d’autres navigateurs et les fins au dixième essai depuis l’application Windows n’ont pas été vérifiées dans ce parcours.

## Limites

Les résultats valent pour les scénarios et environnements décrits. Ils ne garantissent pas l’absence de tout défaut. Les lecteurs d’écran, les autres téléphones et l’installation avec d’autres navigateurs sur ordinateur n’ont pas été essayés. L’ouverture des menus natifs n’a pas été confirmée avec l’outil de Codex. Les tests du tirage vérifient les couleurs possibles et les réinitialisations, sans étude statistique du hasard.

Le hors-ligne n’est pas développé. Aucun gestionnaire de cache (« service worker ») n’est ajouté : l’installation utilise le manifeste et `installation.js`, qui ne lit ni ne modifie la partie. Les icônes et le QR sont des fichiers du projet, sans service externe appelé par le jeu. Le scan du QR avec l’appareil photo et l’installation Android restent non vérifiés ; ce ne sont pas des échecs constatés.

## Essai du jeu par une camarade

Le 9 décembre 2026, une camarade de classe a testé le site public sur un ordinateur portable Acer sous Windows, avec Microsoft Edge. Elle indique avoir utilisé la souris et consulté les règles, sans explication orale.

Elle a trouvé le jeu fluide et simple à prendre en main. Une proposition incomplète a été refusée avec une explication, sans modifier le compteur ni l’historique. Une proposition complète a correctement enregistré les choix définitifs et affiché les deux nombres d’indices. Les propositions précédentes sont restées consultables et « Nouvelle partie » a réinitialisé le jeu. Les commandes et les résultats ont été jugés lisibles, sans ouverture involontaire de liste.

Elle suggère d’afficher le code secret après une défaite et d’expliquer les commandes du clavier dans les règles.

Les versions de Windows, d’Edge et du jeu n’ont pas été relevées. L’utilisation déclarée étant la souris, cette fiche ne permet pas de confirmer un parcours entièrement au clavier. Ces essais ne vérifient pas non plus le calcul exact des indices avec un code connu.

## Améliorations et vérifications

L’étudiant a retenu les deux suggestions de sa camarade. Dans `7203b3a`, Codex a ajouté l’aide « Jouer au clavier » aux règles et l’affichage des quatre couleurs nommées après une défaite. Une nouvelle partie masque à nouveau le code.

Le mode test (`?test=1`) conserve le secret masqué, conformément au contrat 0.2. Pour le jeu normal, l’étudiant a choisi de le révéler après la fin. L’annexe indique que la combinaison reste « fixe et cachée », sans préciser ce moment ; cette interprétation n’a pas été confirmée par le professeur.

### Contrôles de Codex

Sur les fichiers ensuite sauvegardés dans `7203b3a`, sous **Windows avec Node.js 24.24.0**, les **47 tests du moteur et de l’API ont réussi**. Avec **Edge 158.0.4370.61 sans interface visible**, les **12 contrôles locaux**, puis les **12 contrôles sur le site public**, ont également réussi.

Le code devait rester caché pendant les neuf premiers essais, apparaître dans le bon ordre après la dixième erreur, puis disparaître à la nouvelle partie : résultats obtenus avec deux codes couvrant les six couleurs et les répétitions. Le mode test n’affichait ni ne renvoyait le secret. Le clavier, la victoire au dixième essai, les refus et le blocage après la fin restaient fonctionnels. Aucune erreur JavaScript n’a été relevée.

Le déploiement GitHub Pages a réussi et les cinq fichiers publics contrôlés correspondaient à `7203b3a` (HTTP 200). Les captures à 320 et 390 pixels étaient lisibles, sans débordement. Les tirages étaient préparés uniquement dans le navigateur de contrôle, sans modification du jeu publié ; ces fenêtres simulées ne remplaçaient pas un essai sur téléphone.

### Essai local par l’étudiant — Windows avec Firefox

Les **six étapes**, à `http://127.0.0.1:8000/` sans `?test=1`, devaient vérifier l’ouverture, la clarté de l’aide, les commandes au clavier, le masquage à neuf essais, la révélation après défaite et la remise à zéro suivie d’un nouvel essai. **Tout a fonctionné comme prévu selon l’étudiant**, qui a trouvé l’aide claire et n’a signalé aucune difficulté. Les fichiers ont ensuite été sauvegardés dans `7203b3a`. Cet essai local ne vérifiait pas le mode test commun ni la publication.

### Essai public par l’étudiant — iPhone 16 avec Safari

Les **cinq étapes** portaient sur l’ouverture dans Safari, la lecture de l’aide, neuf essais incorrects avec le secret masqué, la défaite avec les quatre couleurs nommées et une nouvelle partie permettant de rejouer. **L’étudiant confirme tous les résultats attendus**, notamment les noms lisibles, les dix essais consultables, la validation bloquée après la défaite et l’absence d’ouverture involontaire de liste. Aucune difficulté n’a été signalée. La référence publiée était `78cc5d7`, avec les mêmes fichiers du jeu que `7203b3a`.

Les versions exactes de Windows, Firefox, iOS et Safari n’ont pas été précisées. Ces retours n’ont pas été rejoués par Codex sur les appareils de l’étudiant. Le parcours iPhone vérifiait la lecture de l’aide, pas l’utilisation d’un clavier physique, du mode test ou de l’icône installée. La camarade n’a pas encore essayé les deux ajouts.

## Sources

- [Sujet officiel, édition 2.1](<doc/Projet — Code secret en couleurs, inspiré du Mastermind.pdf>) : annexe `code-couleurs-1.0`, page 4, pour les règles ; page 2 pour les jalons.
- [API commune de test 0.2, édition Google 1.5](<doc/API commune de test — Code secret en couleurs.pdf>) : contrat des fonctions et des résultats, disponible dans le projet depuis le 17 novembre.
- [Guide README, version 1.0](<doc/Rédiger un bon README.md — Guide général.pdf>).
- [Guide AGENTS, version 1.0](<doc/Créer un bon fichier AGENTS.md — Guide général.pdf>).
- Pour l’installation, références techniques consultées le 25 novembre 2026 : [critères de Chrome (web.dev)](https://web.dev/articles/install-criteria), [guide PWA de MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable) et [ajout à l’écran d’accueil sur iPhone (Apple)](https://support.apple.com/guide/iphone/bookmark-a-website-iph42ab2f3a7/ios).
