# Code secret

Code secret est un jeu individuel de déduction inspiré du Mastermind : il faut retrouver quatre couleurs en dix essais maximum. Ce projet est réalisé à la HEG Genève avec l’aide de Codex pour le développement, les vérifications et la documentation.

**[Jouer en ligne](https://davaub.github.io/Mastermind/)** · **[Consulter le dépôt GitHub](https://github.com/Davaub/Mastermind)**

## État du projet

Le jeu publié comprend les propositions modifiables, les indices, l’historique, les règles et la nouvelle partie. L’API commune 0.2 utilise la même partie que l’interface. Les essais décrits plus bas couvrent le jeu public avec Firefox sur Windows, le toucher sur iPhone 16 avec Safari et l’installation sur iPhone avec Safari et sur Windows avec Edge.

**Reste à réaliser :** la capsule vidéo. L’essai par une camarade est réalisé et consigné plus bas. Ses deux suggestions ont été intégrées, essayées par l’étudiant en local sur Windows avec Firefox, puis publiées et vérifiées par Codex sur le site public le 12 décembre. L’étudiant a également confirmé leur fonctionnement sur le site public avec son iPhone 16 et Safari. Le tag `final` sera créé après validation de la version à remettre.

Le jeu ne nécessite ni compte ni serveur applicatif et ne collecte aucune donnée personnelle. Il n’intègre ni paiement, classement en ligne, service d’IA ou clé API. Le hors-ligne et les mises à jour en arrière-plan ne sont pas développés.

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

Après une validation au clavier, le premier emplacement est automatiquement sélectionné pour préparer l’essai suivant. Si la proposition est incomplète, la sélection revient au premier emplacement encore vide. Ce retour est également prévu après une nouvelle partie lancée au clavier. Avec la souris ou l’écran tactile, vous choisissez vous-même l’emplacement à modifier.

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

Ouvrir le [mode test public](https://davaub.github.io/Mastermind/?test=1), ou le [mode test local](http://127.0.0.1:8000/?test=1) après lancement. La partie attend son démarrage. Sans `test=1`, le jeu démarre normalement et `window.codeSecretTest` n’est pas révélé.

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

### Contrôles de Codex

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

### Essais réalisés par l’étudiant

Ces essais servent à vérifier le jeu dans des conditions réelles, en complément des tests automatiques. Les résultats ci-dessous reprennent les retours de l’étudiant : ils n’ont pas été rejoués par Codex lors de leur rédaction. Les versions exactes de Windows, Firefox, iOS et Safari n’ont pas été précisées.

#### Premiers essais et utilisation au clavier — 12 novembre

Sur `v0.1.0` avec le correctif de lancement, l’étudiant a confirmé quatre points : ouvrir le jeu, obtenir un refus expliqué avec seulement trois couleurs sans consommer d’essai, enregistrer une proposition complète avec ses indices, puis remettre la partie à zéro. Il a trouvé les informations claires. Le navigateur et la méthode exacte de lancement ne sont pas connus pour ce premier parcours.

Le parcours clavier, sur `641a89c`, vérifiait ensuite le passage entre les commandes avec **Tab**, le choix des couleurs avec les flèches, la validation avec **Entrée** et la nouvelle partie. L’étudiant a confirmé leur fonctionnement, mais signalé deux gênes : **Tab** finissait par quitter le jeu, et les flèches s’arrêtaient à la dernière couleur. Ces observations ont conduit au lien de retour et au parcours des couleurs en boucle, expliqués dans les choix de conception.

**Bilan :** les actions principales ont fonctionné ; les deux remarques ont donné lieu à des adaptations. Ce retour initial ne constitue pas à lui seul une vérification de ces adaptations.

#### API et boutons du jeu en local — 17 et 21 novembre

Les essais ont eu lieu sur **Windows avec Firefox**, à `http://127.0.0.1:8000/?test=1`. L’objectif était de vérifier que les instructions envoyées à l’API et les actions effectuées avec les boutons concernent bien la même partie.

Le 17 novembre, l’étudiant a confirmé les **huit étapes de découverte de l’API**, depuis l’ouverture du mode test et de la console jusqu’à la nouvelle partie. La configuration devait indiquer quatre couleurs, dix essais et les répétitions autorisées. Avec le secret imposé rouge, rouge, bleu, vert, proposer quatre rouges devait donner deux bien placées et aucune mal placée au premier essai. Une proposition de trois couleurs devait ensuite être refusée sans ajouter d’essai ; le secret exact devait donner la victoire au deuxième. Tous ces résultats ont été confirmés, ainsi que la remise à zéro par **« Nouvelle partie »**. L’essai concernait les fichiers locaux intégrant l’API, à partir de `f8600ed`, avant leur sauvegarde.

Le 21 novembre, un parcours complémentaire de **cinq étapes**, sur `e0a9b55`, utilisait les listes et les boutons après un démarrage par l’API avec le même secret :

1. Le démarrage devait afficher une partie en cours, sans essai ni historique.
2. Valider trois couleurs devait afficher un refus, conserver zéro essai et renseigner `lastError`, qui décrit la dernière erreur dans l’API.
3. Valider quatre rouges devait ajouter un essai avec deux bien placées et aucune mal placée.
4. Valider le secret exact devait donner la victoire au deuxième essai, conserver les deux propositions, désactiver la validation et effacer l’erreur précédente.
5. « Nouvelle partie » devait rétablir une partie en cours, zéro essai, un historique vide et `lastError: null`, c’est-à-dire aucune erreur.

**Résultat observé : réussi selon l’étudiant**, sans différence entre l’écran, les données lues avec `getState()` et les résultats attendus. Ces essais locaux ne vérifiaient pas encore le site public.

#### Jeu publié sur iPhone 16 avec Safari — 21 novembre

Sur le **site public**, référence `fe19d1e`, les cinq étapes portaient sur l’utilisation tactile et la lisibilité :

- Ouvrir le jeu, identifier les couleurs grâce à leur nom et accéder aux règles.
- Valider trois couleurs : le refus devait être expliqué, avec zéro essai et aucun historique ajouté.
- Compléter les quatre emplacements et modifier un choix avant de valider : la proposition enregistrée devait correspondre aux choix et ajouter un essai avec ses indices.
- Consulter les propositions précédentes et leurs indices sans perdre les résultats déjà obtenus.
- Lancer une nouvelle partie : les choix et l’historique devaient être effacés et le compteur remis à zéro, avec la possibilité de rejouer.

Le parcours vérifiait également qu’un toucher sur **« Valider la proposition »** ou **« Nouvelle partie »** n’ouvrait plus involontairement une liste de couleurs, après le problème rencontré lors des premiers essais sur Safari.

**Résultat observé : les cinq étapes ont réussi sans difficulté selon l’étudiant.** Cet essai concernait l’interface tactile ; il ne comprenait ni appels directs à l’API, ni victoire au dixième essai, ni défaite après dix essais sur téléphone.

#### API sur le site public avec Firefox — 21 novembre

Sur **Windows avec Firefox**, référence `fe19d1e`, le parcours de **sept étapes** devait vérifier le mode test et la correspondance entre les réponses de l’API et le jeu affiché :

1. Sur l’adresse normale, l’API devait être absente : `typeof window.codeSecretTest` devait renvoyer `"undefined"`.
2. Avec `?test=1`, elle devait annoncer la version 0.2, une combinaison de quatre couleurs parmi six, dix essais et les répétitions autorisées. La partie devait attendre son démarrage, sans historique ni erreur.
3. Imposer rouge, rouge, bleu, vert devait démarrer une partie à zéro essai, avec le secret masqué à l’écran.
4. Proposer rouge, bleu, rouge, vert devait donner **deux bien placées et deux mal placées**, un essai et une entrée d’historique, dans l’API comme à l’écran.
5. Proposer trois couleurs devait donner `invalid-length`, qui signale un mauvais nombre de couleurs, avec une explication et sans changer le compteur, l’historique ou les indices précédents.
6. Proposer le secret exact devait donner la victoire au deuxième essai et désactiver la validation. Envoyer ensuite `null` devait donner `game-finished`, qui signale une partie terminée, sans modifier la victoire ni les deux essais.
7. Cliquer sur **« Nouvelle partie »**, puis valider quatre couleurs à l’écran devait être visible dans l’API : d’abord une partie remise à zéro, puis un essai avec les mêmes couleurs et indices qu’à l’écran.

**Résultat observé : les sept étapes ont réussi selon l’étudiant, sans différence constatée.** Ce parcours a été complété par les scénarios de fin de partie ci-dessous.

#### Victoire au dixième essai et défaite sur le site public — 21 novembre

L’étudiant a réalisé les **huit étapes complémentaires** sur Windows avec Firefox, en mode test public, référence `fe19d1e`. Un secret connu de quatre rouges permettait de préparer les situations sans dépendre du hasard.

**Victoire au dernier essai.** Neuf propositions de quatre bleus devaient laisser la partie en cours, avec neuf essais et neuf résultats à zéro bien placée et zéro mal placée. Une proposition d’un seul rouge devait être refusée avec `invalid-length`, sans consommer le dernier essai. Proposer ensuite quatre rouges devait donner la victoire au dixième essai, avec dix propositions conservées et la validation désactivée.

**Défaite et nouvelle partie.** Après redémarrage avec le même secret, dix propositions de quatre bleus devaient donner une défaite et dix résultats à zéro bien placée et zéro mal placée. Proposer ensuite le bon code devait donner `game-finished`, sans changer la défaite ni les dix essais. Enfin, **« Nouvelle partie »** devait rétablir une partie en cours, zéro essai, un historique vide et aucune erreur.

**Résultat observé : les huit étapes ont réussi selon l’étudiant, sans différence constatée dans l’API ou à l’écran.** Ces scénarios n’ont pas été rejoués sur iPhone.

#### Lien de retour après une victoire — 17 novembre

Sur le site public, depuis un ordinateur avec Firefox, l’étudiant a utilisé **Tab** pour atteindre **« Revenir à la proposition »** après une victoire. Le résultat attendu était de rejoindre le bouton **« Nouvelle partie »**, puis de pouvoir recommencer.

**Résultat observé : réussi selon l’étudiant.** Le lien l’a conduit à ce bouton et il a pu commencer une nouvelle partie. Le système de l’ordinateur et la version exacte du jeu n’ont pas été précisés.

### Corrections : avant et après

**Lancement sous Windows.** Le 12 novembre, `node --version` n’était pas reconnu et le serveur local était arrêté. Le README décrivait un lancement uniquement vérifié dans Codex. L’ajout de `lancer-jeu.cmd`, avec un chemin local de secours, a permis le redémarrage depuis un autre dossier ; l’étudiant a confirmé la reprise. Un second lancement signalait le port 8000 occupé sans arrêter le premier serveur. Correctif : `641a89c`.

Le 21 novembre, `.node-local` désignait à nouveau un chemin devenu absent après une mise à jour de Codex. Son actualisation a permis le lancement avec Node.js 24.22.3 et le chargement des cinq ressources ; l’étudiant a confirmé le redémarrage et son parcours local. Le double-clic n’a pas été isolé comme test, ni le lancement sur un autre ordinateur.

**Aperçus des couleurs gris.** Le 11 novembre, dans une fenêtre de 320 pixels de large, choisir rouge, bleu, vert et jaune laissait quatre disques gris : `rgb(233,236,227)` au lieu des couleurs choisies. Les règles CSS des couleurs ont été déplacées après celle du fond neutre. Le même essai a ensuite donné les bonnes couleurs, dont `rgb(200,79,79)` pour le rouge. Les six couleurs et le retour au point d’interrogation après réinitialisation ont été contrôlés. **Réussi ; correction incluse dans `v0.1.0`.**

**Ouverture involontaire d’une liste sur Safari.** Sur iPhone 16 avec Safari, toucher « Valider la proposition » ou « Nouvelle partie » ouvrait une liste de couleurs sur `6f39809`. Le retour systématique vers le premier emplacement a été retenu comme cause probable, sans reproduction du menu iOS par Codex. Le correctif `a299db8` réserve ce retour au clavier. Les contrôles sur ordinateur ont confirmé le maintien sur le bouton après un clic et le retour au clavier ; l’étudiant a ensuite confirmé la résolution sur iPhone, sur `c43d997`. **Réussi selon son retour**, puis recontrôlé dans le parcours tactile du 21 novembre.

### Retrouver les détails des étapes antérieures

Les anciens contrôles de J1 et les étapes intermédiaires restent dans le [README sauvegardé sur `576f9a7`](https://github.com/Davaub/Mastermind/blob/576f9a75c693daad7f2c39963e2ef35f0b1b09dc/README.md). Il conserve notamment les 27 tests du 12 novembre sur `c43d997`, puis les 29 tests de préparation du mode test, et les mesures d’affichage. La synthèse actuelle garde les résultats essentiels ; les essais de l’étudiant ci-dessus restent détaillés.

## Installation facultative et QR code

Une **PWA** est une application Web que les navigateurs compatibles peuvent ajouter à l’écran d’accueil ou aux applications de l’ordinateur. Code secret utilise l’icône aux quatre pastilles sur fond vert, validée par l’étudiant. Le lien **« Installer le jeu sur mon appareil »** ouvre un guide dans le jeu ; un bouton apparaît si le navigateur fournit une invitation d’installation.

Sur iPhone, le guide indique **Safari → Partager → Sur l’écran d’accueil → Ajouter**, avec « Ouvrir comme app web » activé si l’option apparaît. Sur Android ou ordinateur, utiliser la commande d’installation de Chrome ou Edge ; Safari récent sur Mac propose « Ajouter au Dock ».

Le [QR code en PNG](images/qr-code.png) et sa [version SVG pour l’impression](images/qr-code.svg) pointent vers [le jeu public et son guide](https://davaub.github.io/Mastermind/#installer). Une connexion Internet reste nécessaire pour ouvrir le jeu ; une nouvelle ouverture ou un rechargement ne conserve pas la partie précédente.

### Vérifications techniques de l’installation — 25 novembre

Sous Windows, Node.js 24.22.3 et Edge 158.0.4370.33 sans interface visible, les **14 contrôles locaux ont réussi**. Le manifeste était lu sans erreur, avec les icônes PNG de 192, 512 et 180 pixels et les chemins relatifs sous `/Mastermind/`. Les invitations acceptées, annulées ou en erreur ont été simulées : les messages attendus apparaissaient sans modifier la partie. Ces simulations n’installaient aucune application sur le système.

Le guide s’ouvrait par son lien et `#installer`, restait consultable sans JavaScript et ne débordait pas horizontalement à 320, 390 et 1280 pixels ; les captures ont été examinées. La boucle des flèches et le lien de retour fonctionnaient. Le QR a été décodé à trois tailles, puis dans les captures à 390 et 1280 pixels. Les fichiers privés restaient refusés par le serveur local.

**Publication `ec34c10` :** les treize fichiers publics ont répondu HTTP 200 avec des contenus identiques à la version Git ; le QR public a été décodé. **Cinq groupes de contrôles publics dans Edge ont réussi** : chargement, guide, manifeste, correspondance API/écran, puis victoire, refus après la fin et nouvelle partie.

### Installation sur iPhone — 8 décembre

**Résultat actuel : réussi selon l’étudiant** sur iPhone 16 avec Safari, version publique `ec34c10`. L’icône est correcte et le jeu fonctionne depuis l’écran d’accueil pour le parcours suivant :

| Comportement vérifié | Résultat attendu |
| --- | --- |
| Ouvrir le jeu depuis l’icône. | Le jeu se lance et ses commandes sont utilisables. |
| Valider une proposition incomplète, puis une complète. | La première est refusée sans essai consommé ; la seconde ajoute un essai avec la proposition et ses indices. |
| Utiliser « Nouvelle partie ». | Les choix, le compteur et l’historique sont réinitialisés ; le joueur peut recommencer. |

L’étudiant a confirmé les trois étapes comme conformes aux résultats attendus.

**Constat initial :** lors du premier ajout depuis Safari après publication, une autre image était utilisée. Cet essai avait échoué pour l’icône. Codex a vérifié que le PNG déclaré pour iPhone répondait HTTP 200 en `image/png`, mesurait 180 × 180 pixels et était entièrement opaque. Les trois icônes et le manifeste publics correspondaient aux fichiers locaux.

**Nouvel essai :** l’étudiant a ouvert directement le PNG et reconnu les quatre pastilles. Il a ensuite utilisé le lien public `?verification=20261208#installer`, puis « Partager → Sur l’écran d’accueil ». L’icône correcte est apparue ; il a ensuite confirmé l’ajout, le lancement et les actions du tableau. Aucun code ni image n’a changé entre ces essais. Une ancienne image conservée par Safari reste une hypothèse ; la cause n’est pas établie.

Les versions d’iOS et Safari sont inconnues. Cet essai ne confirme ni le scan avec l’appareil photo, ni les fins au dixième essai dans l’application installée. Codex n’a pas rejoué le parcours sur téléphone.

### Installation sur Windows avec Edge — 8 décembre 2026

L’étudiant a réalisé les **sept étapes du parcours d’installation sur son ordinateur Windows avec Microsoft Edge**, depuis le site public, version de référence `ec34c10`. L’objectif était de vérifier l’installation, le nom et l’icône, puis de jouer après un lancement depuis Windows.

| Comportement vérifié | Résultat attendu |
| --- | --- |
| Ouvrir le site, lancer l’installation et vérifier l’identité du jeu. | Le jeu est accessible ; l’installation propose le nom « Code secret » et les quatre pastilles sur fond vert. |
| Fermer la fenêtre installée, puis rechercher et ouvrir Code secret dans Démarrer. | Le jeu se lance dans une fenêtre dédiée et ses commandes sont utilisables. |
| Valider trois couleurs, puis compléter et valider les quatre emplacements. | La proposition incomplète est refusée avec une explication, sans essai ni historique ajouté ; la proposition complète ajoute un essai avec ses indices. |
| Utiliser « Nouvelle partie ». | Les choix et l’historique sont effacés, le compteur revient à zéro et une nouvelle proposition est possible. |

**Résultat observé et statut :** l’étudiant confirme que les sept étapes ont fonctionné comme prévu, avec le nom et l’icône corrects et un lancement réussi depuis le menu Démarrer. **Réussi selon son retour pour ce parcours.**

**Limites :** la version de Windows (10 ou 11) et celle d’Edge n’ont pas été précisées. Cet essai ne vérifie pas l’installation avec les autres navigateurs ni les fins de partie au dixième essai depuis l’application Windows. Aucun nouveau test du jeu n’a été exécuté par Codex lors de la consignation de ce retour.

## Limites et travail restant

Les résultats valent pour les scénarios et environnements décrits. Ils ne garantissent pas l’absence de tout défaut. Les lecteurs d’écran, les autres téléphones et l’installation avec d’autres navigateurs sur ordinateur n’ont pas été essayés. L’ouverture des menus natifs n’a pas été confirmée avec l’outil de Codex. Les tests du tirage vérifient les couleurs possibles et les réinitialisations, sans étude statistique du hasard.

Le hors-ligne n’est pas développé. Aucun gestionnaire de cache (« service worker ») n’est ajouté : l’installation utilise le manifeste et `installation.js`, qui ne lit ni ne modifie la partie. Les icônes et le QR sont des fichiers du projet, sans service externe appelé par le jeu. Le scan du QR avec l’appareil photo et l’installation Android restent non vérifiés ; ce ne sont pas des échecs constatés.

**Essai par une camarade : réalisé le 9 décembre 2026**, avec les résultats, les limites et les suites données ci-dessous. Selon la clarification du professeur transmise par l’étudiant le 21 novembre, un camarade doit tester **Code secret** pour recueillir ses remarques. Cette précision remplace la formulation du sujet PDF sur l’essai du jeu d’un camarade.

## Essai du jeu par une camarade — 9 décembre 2026

Le 9 décembre 2026, une camarade de classe a testé le site public sur un ordinateur portable Acer sous Windows, avec Microsoft Edge. Elle indique avoir utilisé la souris et consulté les règles, sans explication orale.

Elle a trouvé le jeu fluide et simple à prendre en main. Une proposition incomplète a été refusée avec une explication, sans modifier le compteur ni l’historique. Une proposition complète a correctement enregistré les choix définitifs et affiché les deux nombres d’indices. Les propositions précédentes sont restées consultables et « Nouvelle partie » a réinitialisé le jeu. Les commandes et les résultats ont été jugés lisibles, sans ouverture involontaire de liste.

Elle suggère d’afficher le code secret après une défaite et d’expliquer les commandes du clavier dans les règles.

Les versions de Windows, d’Edge et du jeu n’ont pas été relevées. L’utilisation déclarée étant la souris, cette fiche ne permet pas de confirmer un parcours entièrement au clavier. Ces essais ne vérifient pas non plus le calcul exact des indices avec un code connu.

### Suites données — 12 décembre 2026

L’étudiant a retenu les deux suggestions. Codex a ajouté une aide « Jouer au clavier » dans les règles : Tab, Maj+Tab, flèches et Entrée. Dans le jeu normal, le code est désormais révélé uniquement après une défaite, avec quatre couleurs nommées dans l’ordre. Une nouvelle partie efface cette solution et masque à nouveau le code. Ces ajouts sont publiés dans la version `7203b3a`.

Le mode test commun conserve le secret masqué, même après une défaite : le contrat 0.2 interdit un affichage séparé de la solution et son ajout aux réponses de l’API. Pour le jeu normal, révéler le code après la fin est un choix de l’étudiant. L’annexe indique que la combinaison reste « fixe et cachée », sans préciser le comportement après la fin ; cette interprétation n’a pas été confirmée par le professeur.

**Vérifications de Codex : réussies** sur les fichiers locaux du 12 décembre, ensuite sauvegardés dans `7203b3a`. Sous Windows, les **47 tests du moteur et de l’API ont réussi** avec Node.js 24.24.0. Les **12 contrôles locaux dans Edge 158.0.4370.61 sans interface visible** ont également réussi sous le chemin `/Mastermind/` :

- Le code devait rester masqué au démarrage et pendant les neuf premiers essais, puis apparaître après la dixième erreur : comportement obtenu, avec les noms, les répétitions et l’ordre corrects. Deux codes ont permis de contrôler les six couleurs.
- Une nouvelle partie devait effacer la solution, remettre compteur et historique à zéro et permettre de rejouer : comportement obtenu. La victoire au dixième essai et le blocage après la fin restent fonctionnels.
- En mode test, une défaite devait conserver le masquage, sans secret dans les réponses de l’API : comportement obtenu, y compris après un refus et un redémarrage. Un démarrage invalide a conservé l’écran précédent.
- Les commandes décrites dans l’aide devaient rester utilisables : flèches en boucle, Tab, Maj+Tab et activation par Entrée ont fonctionné. La solution et les règles n’ont pas débordé aux largeurs simulées de 320 et 390 pixels ; les captures ont été examinées. Aucune erreur JavaScript n’a été relevée.

Ces contrôles de Codex concernent la version locale et des fenêtres de navigateur simulant de petites largeurs. Les essais réels de l’étudiant sur ordinateur et iPhone, ainsi que les vérifications publiques, sont décrits ci-dessous. La camarade n’a pas encore essayé les deux ajouts.

### Essai des améliorations par l’étudiant — 12 décembre 2026

L’étudiant a suivi les **six étapes du parcours local sur Windows avec Firefox**, à `http://127.0.0.1:8000/`, sans `?test=1`. Il confirme que tout a fonctionné comme prévu, que l’aide au clavier est claire et qu’il n’a rencontré aucune difficulté :

1. Ouvrir le jeu local et recharger les fichiers : le jeu est accessible.
2. Consulter « Jouer au clavier » dans les règles : les commandes sont expliquées et le texte est lisible.
3. Essayer Tab, Maj+Tab, les flèches en boucle et Entrée : les déplacements, le choix des couleurs et la validation correspondent à l’aide.
4. Atteindre neuf propositions incorrectes : la partie continue et le code reste masqué.
5. Valider une dixième proposition incorrecte : la défaite affiche le code avec les noms des quatre couleurs dans l’ordre ; les dix essais restent consultables et la validation est bloquée.
6. Lancer une nouvelle partie, puis valider une proposition complète : la solution disparaît, le compteur et l’historique sont remis à zéro, puis le jeu accepte un nouvel essai.

**Résultat observé : les six étapes ont réussi selon l’étudiant, sans écart signalé par rapport aux résultats attendus.** L’essai porte sur les fichiers locaux du 12 décembre, ensuite sauvegardés dans `7203b3a`. Les versions exactes de Windows et de Firefox n’ont pas été précisées. Ce retour ne vérifie ni la publication, ni le mode test commun, ni l’utilisation sur téléphone ; Codex n’a pas rejoué le parcours lors de sa consignation.

### Vérifications des améliorations sur le site public — 12 décembre 2026

Après l’envoi de `7203b3a` sur `main`, le déploiement GitHub Pages a réussi. Les cinq fichiers du jeu contrôlés (`index.html`, `style.css`, `interface.js`, `jeu.js` et `api-test.js`) ont répondu HTTP 200 et correspondaient exactement à cette version.

Sous Windows avec **Edge 158.0.4370.61 sans interface visible**, les **12 contrôles publics ont réussi** : l’aide et ses commandes sont utilisables ; le code reste masqué pendant les neuf premiers essais, puis apparaît avec les noms dans le bon ordre après la dixième erreur ; une nouvelle partie efface la solution et réinitialise le jeu. Le mode test conserve le masquage et ne renvoie aucun secret dans les réponses de l’API. La victoire au dixième essai, les refus et le lien de retour restent fonctionnels. Aucune erreur JavaScript n’a été relevée.

Les tirages ont été préparés uniquement dans le navigateur de contrôle pour connaître les résultats attendus, sans modifier les fichiers publiés. Les captures à petite largeur ont été examinées, sans débordement constaté à 320 et 390 pixels. Ces vérifications ne constituent ni un nouvel essai public de l’étudiant avec Firefox, ni un essai sur un vrai téléphone.

### Essai des améliorations sur iPhone par l’étudiant — 12 décembre 2026

Sur son **iPhone 16 avec Safari**, l’étudiant a suivi les **cinq étapes sur le site public**, à l’adresse normale sans `?test=1`. La version de référence publiée au moment du parcours est `78cc5d7`, qui conserve les fichiers du jeu de `7203b3a` :

1. Ouvrir le site et recharger la page : le jeu est accessible.
2. Lire « Jouer au clavier » dans les règles : l’aide est lisible, sans texte coupé ni déplacement horizontal nécessaire.
3. Atteindre neuf propositions incorrectes : le code reste masqué et la validation n’ouvre pas involontairement une liste de couleurs.
4. Valider la dixième proposition incorrecte : le code apparaît avec les quatre couleurs nommées dans l’ordre ; les noms sont lisibles, les dix essais restent consultables et la validation est désactivée.
5. Toucher « Nouvelle partie », puis valider une proposition complète : la solution disparaît, les points d’interrogation reviennent, le compteur et l’historique sont réinitialisés et il est possible de rejouer, sans ouverture involontaire de liste.

**Résultat observé : les cinq étapes ont réussi selon l’étudiant, sans difficulté signalée.** Il confirme explicitement la lisibilité des noms des couleurs révélées. Les résultats correspondent aux attendus du parcours. Les versions d’iOS et de Safari n’ont pas été précisées. Cet essai tactile vérifie la lecture de l’aide, pas les commandes avec un clavier physique ; il ne vérifie ni le mode test commun ni le lancement depuis l’icône installée. Codex n’a pas rejoué ce parcours sur téléphone.

## Reprendre le projet et remettre J2

| Fichier | Rôle |
| --- | --- |
| `index.html`, `style.css` | Contenu et apparence de la page. |
| `jeu.js` | Règles, état de la partie et calcul des indices. |
| `interface.js`, `api-test.js` | Interactions et affichage ; adaptation au contrat de test commun. |
| `manifest.webmanifest`, `installation.js`, `images/` | Description de l’application installable, guide et bouton d’installation, icônes et QR code. |
| `jeu.test.mjs`, `api-test.test.mjs` | Tests automatiques des règles et de l’API avec le moteur réel. |
| `serveur.mjs`, `lancer-jeu.cmd` | Prévisualisation locale ; seuls les fichiers du jeu sont servis. |
| `AGENTS.md`, `doc/`, `.gitignore` | Consignes, sources et exclusions des fichiers privés ou propres à la machine. |

Le travail suit **Cadrer → Confier → Examiner → Vérifier → Documenter** et se poursuit dans `main`, qui fournit le site public. Aucun commit, tag, envoi ou publication sans accord de l’étudiant. Le [tag `jalon-1`](https://github.com/Davaub/Mastermind/tree/jalon-1) conserve J1 ; son document Word a été préparé, mais le dépôt sur Cyberlearn n’est pas confirmé ici.

**J2 : 18 décembre 2026 au soir**, à l’heure indiquée sur Cyberlearn. L’essai par une camarade est réalisé et consigné ci-dessus. Il reste à enregistrer une capsule individuelle de **4 à 5 minutes**, écran et voix : montrer le jeu et une règle vérifiée, expliquer un test et une correction, justifier une décision avec Codex et une limite réelle.

Les deux améliorations issues du retour de la camarade sont sauvegardées et publiées dans `7203b3a`, après l’essai local réussi de l’étudiant. Codex les a également vérifiées sur le site public, puis l’étudiant a confirmé les cinq étapes sur son iPhone 16 avec Safari. Après validation de la version réellement retenue et avec l’accord de l’étudiant, créer le **tag `final`**, encore absent. Vérifier aussi que la vidéo correspond à cette version.

Le document préparatoire **`jalon2_aubert.docx`**, conservé hors du dépôt public, contient les deux liens et indique que `final` reste à créer. Il sera finalisé après cette étape. L’étudiant déposera ensuite le Word et, séparément, la vidéo sur **Cyberlearn** ; la vidéo et les conversations restent hors de GitHub public.

Le modèle de départ du cours n’a pas été fourni. Aucun outil de test enseignant n’est destiné à être distribué aux étudiants ; les vérifications du projet ne dépendent pas de sa réception.

## Sources

- [Sujet officiel, édition 2.1](<doc/Projet — Code secret en couleurs, inspiré du Mastermind.pdf>) : annexe `code-couleurs-1.0`, page 4, pour les règles ; page 2 pour les jalons.
- [API commune de test 0.2, édition Google 1.5](<doc/API commune de test — Code secret en couleurs.pdf>) : contrat des fonctions et des résultats, disponible dans le projet depuis le 17 novembre.
- [Guide README, version 1.0](<doc/Rédiger un bon README.md — Guide général.pdf>).
- [Guide AGENTS, version 1.0](<doc/Créer un bon fichier AGENTS.md — Guide général.pdf>).
- Pour l’installation, références techniques consultées le 25 novembre 2026 : [critères de Chrome (web.dev)](https://web.dev/articles/install-criteria), [guide PWA de MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable) et [ajout à l’écran d’accueil sur iPhone (Apple)](https://support.apple.com/guide/iphone/bookmark-a-website-iph42ab2f3a7/ios).
