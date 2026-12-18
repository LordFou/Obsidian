# Projet personnel : exploration de la culture vidéoludique

> Contexte portable pour Obsidian, puis un futur dépôt GitHub personnel. Document de réflexion évolutif, non cahier des charges figé. Dernière mise à jour : décembre 2026.

## 1. Vision et contraintes

Créer un jeu de découverte de la culture et de l'histoire des jeux vidéo. Commencer par une **encyclopédie interactive avec des défis visuels**, des fiches de jeux et, progressivement, une progression inspirée des RPG. Un univers explorable avec un personnage en 2D ou 3D reste une possibilité lointaine, pas une exigence du prototype.

- Projet personnel, expérimental, sans échéance ; peu de temps disponible.
- Budget proche de **0 €** ; privilégier les outils gratuits et libres/open source.
- Apprendre un véritable moteur de jeu, pas seulement construire un site web classique.
- Développeur expérimenté en C#/.NET métier, débutant en Godot et GDScript.
- IA autorisée pour expliquer, conseiller, relire et générer des fragments ciblés, mais **l'utilisateur garde la maîtrise du code**.
- Avancer **une étape et une décision à la fois**. Garder de petits jalons fonctionnels.
- Signaler les choix ✅ évolutifs, ⚠️ compromis à surveiller et ❌ enfermants ; éviter la surarchitecture.

## 2. Orientation technique actuelle

| Sujet | Choix / statut |
|---|---|
| Moteur | **Godot 4**, retenu |
| Langage client | **GDScript**, retenu |
| Première forme du jeu | Interface encyclopédique interactive et quiz |
| Diffusion privilégiée | **Web**, pour partager un lien de test facilement |
| Autre plateforme | PC possible |
| Exploration 2D/3D | Piste future, non planifiée |
| Backend / comptes | Aucun pour le prototype |
| Hébergement Web | À choisir plus tard : itch.io ou GitHub Pages, par exemple |
| Gestion du code | Git, futur GitHub personnel |
| Documentation | Markdown dans un coffre Obsidian personnel |

**Pourquoi GDScript ?** Godot 4 permet l'export Web des projets GDScript, alors que les projets Godot 4 écrits en C# ne sont pas officiellement exportables vers le Web dans la documentation consultée. Ce point a fait évoluer le choix initial Godot + C#.

Référence : https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html

⚠️ Tester tôt l'export Web, la lisibilité et les performances dans les navigateurs. Une expérience 3D future peut imposer d'autres contraintes graphiques. Un backend C#/.NET reste envisageable plus tard, indépendamment du langage client.

### Alternatives examinées, non retenues actuellement

- **Godot 4 + C#** : écarté pour le client initial en raison de l'absence d'export Web officiel.
- **Godot 3 + C#** : Web possible, mais génération plus ancienne du moteur.
- **Phaser + TypeScript** : excellente alternative pour le Web 2D, conservée en réserve ; moins cohérente avec le souhait d'explorer éventuellement un monde 3D dans un moteur complet.
- **Unity + C#** : Web possible, mais moteur propriétaire et environnement plus lourd.
- **GDevelop** : prototypage rapide, approche plus visuelle que la programmation souhaitée.
- **Defold + Lua** : alternative viable, sans avantage décisif identifié ici.
- **ASP.NET Core / Angular comme jeu principal** : non retenu car le but est aussi d'apprendre un moteur ; une interface web séparée pourra être reconsidérée.

## 3. Deux modes de jeu envisagés

### Mode A : identifier le jeu (premier prototype)

Une image d'un jeu est affichée ; le joueur **saisit librement le titre** (pas de QCM). Des variantes de titres / alias pourront être acceptées par une vérification déterministe.

- Images sélectionnées par le créateur : **map**, gameplay, écran d'accueil, HUD/interface, inventaire, personnages, etc.
- **Plusieurs images et catégories possibles pour un même jeu** ; chaque image peut donner lieu à une question distincte.
- **Première tentative gratuite** ; chaque tentative supplémentaire coûte des points.
- **Indices choisis librement** par le joueur, avec un coût en points propre à chaque indice ; plus d'ordre imposé.
- Révéler la solution à la fin si le joueur échoue ; **nombre maximal de tentatives et règle de fin encore à fixer**.
- Score initial, prix des indices, pénalité par tentative et gestion d'un score épuisé : **ouverts**.

⚠️ Ancienne idée **remplacée** : une erreur révélait automatiquement l'indice suivant, avec des indices dans un ordre prédéfini. Ce n'est plus la mécanique retenue.

### Mode B : dater le jeu (mode distinct, ultérieur)

Afficher une image et demander **l'année de sortie originale** du jeu. Une piste de score est de récompenser la proximité de l'année proposée, mais ni barème ni nombre de tentatives ne sont décidés.

Les deux modes peuvent réutiliser le catalogue de jeux et les images, mais nécessitent des règles distinctes de réponse, validation et score. **Ne développer que le mode A dans le premier prototype.**

## 4. Données et fiches encyclopédiques

Une fiche représente prioritairement **un jeu lors de sa première sortie**, plutôt que chaque portage, édition, remake ou remaster. Les versions ultérieures peuvent être mentionnées, mais ne sont pas à modéliser exhaustivement maintenant. Cas particuliers à traiter au besoin.

### Champs possibles, inspirés du template Obsidian existant

- **Informations générales** : titre, année, studio, personnalités, éditeur, plateformes, franchise, genres, résumé.
- **Détails techniques** : moteur, graphismes, audio, réception critique / notes, gameplay, durée.
- **Histoire et univers** : lieux, époque, personnages, ennemis, thèmes, influences, jeux inspirés, jeux comparables.
- **Anecdotes, curiosités et liens documentaires**.

Les fiches **peuvent être incomplètes**. Distinguer faits uniques, valeurs multiples (genres), textes libres, relations historiques et anecdotes. Les relations « influencé par », « a inspiré » et « comparable à » ne sont pas équivalentes.

### Sources envisagées

- **IGDB** : candidat principal pour les métadonnées de jeux ; API gratuite sous conditions pour usage non commercial, authentification Twitch.
- **RAWG** : alternative ou complément ; offre gratuite et attribution requise selon conditions.
- **Wikidata** : enrichissement historique et relations entre entités.
- **MobyGames** : source potentielle, API hobbyiste payante, non prioritaire.
- **Obsidian personnel** : encyclopédie Markdown alimentée librement par l'utilisateur, à conserver indépendante du jeu.

⚠️ Accès API gratuit ≠ licence libre des données ou des images. Vérifier les conditions d'utilisation, de stockage, d'attribution et de redistribution avant publication.

## 5. Préparation des questions et séparation administration / jeu

**Décision conceptuelle forte : les sources externes ne sont consultées que lors de la préparation du contenu, jamais pendant la partie.**

### Côté création / administration

1. Chercher un jeu et consulter une ou plusieurs API ainsi que les notes Obsidian.
2. Réaliser une **fusion contrôlée** : compléter, comparer, sélectionner, corriger, conserver les provenances utiles.
3. Choisir une image et sa catégorie.
4. Choisir les indices disponibles et leurs coûts.
5. Composer la fiche détaillée qui sera montrée au joueur.
6. Enregistrer, prévisualiser, valider et publier la question dans le catalogue propre au jeu.

Pour les genres, plusieurs classifications peuvent être compatibles et ne doivent pas être arbitrairement écrasées. Les contradictions factuelles (dates, etc.) doivent pouvoir être arbitrées.

**Orientation provisoire :** une interface d'administration **dans Godot**, réutilisant des composants d'affichage et de prévisualisation. Ne pas la développer pour le prototype 0.1.

États possibles du contenu : **brouillon**, **prêt**, **publié**. À préciser plus tard.

### Côté joueur

Le jeu lit **uniquement son catalogue de questions et fiches publiées**, enregistré dans ses propres données. Il ne contacte ni IGDB, ni RAWG, ni Obsidian pour jouer. Le prototype peut être autonome et fonctionner sans backend.

### Concepts à distinguer, sans imposer de classes maintenant

- **Game** : identité interne stable du jeu, données encyclopédiques validées, références externes facultatives.
- **Question** : jeu concerné, image, catégorie, mode, indices et coûts.
- **GameMode** : règles spécifiques de réponse, validation et score.
- **Fiche détail publiée** : sélection éditoriale destinée au joueur.
- **Résultats / progression joueur** : données distinctes du catalogue publié.

✅ Séparer données, règles et présentation pour réutiliser une fiche dans le quiz, l'encyclopédie et, peut-être un jour, un monde explorable.

⚠️ Ne pas coupler les objets du jeu aux schémas IGDB/RAWG ni exposer des secrets d'API dans un export Web. Les imports et l'outil de préparation devront être conçus en conséquence.

## 6. Progression RPG et idées futures

**À conserver sans implémentation ni calendrier :**

- XP, niveaux, statistiques de connaissances par genre, époque ou plateforme.
- **Titres RPG** attribués selon les jeux reconnus et les domaines maîtrisés ; possibles rôles d'explorateur, historien ou archiviste.
- Distinguer **activité**, **connaissance/réussite**, **préférences** et **contributions**.
- Défis quotidiens, éventuellement identiques pour tous ; pas prioritaires pour tester le concept.
- Fiches de jeux débloquées, collections, régions ou périodes historiques à découvrir.
- **Personnage se déplaçant** dans un univers ou musée vidéoludique en 2D/3D, hypothèse lointaine.

### Équilibrage dynamique par statistiques (futur)

- Si une question n'est presque jamais résolue, envisager d'augmenter son score de départ.
- Si un indice conduit très souvent à une bonne réponse, envisager d'augmenter son malus.
- Statistiques potentielles : réussite par question/mode, tentatives, indices choisis, abandons.
- ⚠️ Éviter les ajustements sur quelques parties : seuil d'échantillon, bornes, révisions périodiques et historique des barèmes seraient nécessaires. Aucune formule n'est choisie.

### Contributions communautaires (futur non planifié)

- Joueurs pouvant proposer images, questions, corrections, anecdotes et liens pertinents.
- Possibilité de débloquer ces activités via la progression RPG / XP, **sans confondre progression et autorisation de sécurité**.
- **Super-admin** : créer, éditer, valider, publier les propositions.
- **Interface de contribution joueur** : soumettre une proposition, sans publication directe.
- Nécessiterait à terme comptes, permissions, modération, stockage partagé et contrôle des droits des images. **Secondaire et hors prototype.**

## 7. Premier prototype et parcours d'apprentissage

**Prototype 0.1 :** quelques questions préparées manuellement, images locales, saisie libre du titre, validation simple, possibilité de demander des indices et de passer à la question suivante. Les règles de coûts sont retenues conceptuellement, mais le barème et les statistiques avancées peuvent attendre. Pas d'admin, pas d'API, pas de comptes.

**Premiers pas sur le PC personnel :**

1. Installer **Godot 4 standard**, sans besoin de SDK .NET.
2. Créer un projet GDScript vide.
3. Découvrir scènes, nœuds, arbre de scènes, signaux et `Control`.
4. Afficher une première interface avec image et champ de réponse.
5. Tester rapidement une **exportation Web minimale**.
6. Développer le mode A progressivement, en conservant une version jouable.

Pas de long tutoriel généraliste obligatoire. Apprendre Godot à partir des besoins du projet, avec de courtes explications avant chaque étape.

## 8. Idées non retenues, reportées ou remplacées

| Piste | Statut | Pourquoi / quand réexaminer |
|---|---|---|
| Refaire Pong / Breakout | Non retenue | Préférence pour un concept original ; exercices ponctuels possibles. |
| QCM | Écarté | Jugé trop réducteur ; saisie libre privilégiée. |
| Suggestions automatiques de titres | Reporté | Ergonomie possible plus tard, mais complexité inutile au départ. |
| Indices révélés automatiquement après erreur | **Remplacé** | Le joueur choisit et paie ses indices. |
| Indices dans un ordre fixe | **Remplacé** | Sélection libre avec coûts. |
| Godot + C# | **Remplacé** | Godot 4 + GDScript choisi pour l'export Web. |
| Site web classique comme jeu principal | Non retenu | Souhait d'apprendre un moteur et de garder l'option d'un monde explorable. |
| Backend, DB serveur, comptes, classement | Reporté | Non nécessaires au prototype local / Web statique. |
| Interface d'administration complète | Reporté | Préparer d'abord quelques questions à la main. |
| Import et fusion automatiques de toutes les sources | Reporté | La fusion contrôlée est la cible ; pas de moteur générique prématuré. |
| Vérification des titres par IA | Non retenu | Alias et comparaison déterministe, gratuite et testable. |
| Questions quotidiennes communes | Reporté | Tester d'abord le gameplay. |
| Score adaptatif, titres RPG, communauté | Futur non planifié | Ne pas les laisser dicter l'architecture du prototype. |
| Ollama / IA locale | Piste future | Dépend du matériel et ajoute de la complexité. |

## 9. Consignes pour un assistant IA personnel

> Aide-moi à développer un jeu personnel avec **Godot 4 + GDScript**, destiné d'abord à une **encyclopédie interactive et à des quiz visuels**, avec une **publication Web** pour les tests. Je connais C#/.NET mais débute sur Godot. Avançons lentement, une étape à la fois. Explique les concepts et compromis avant de coder ; ne génère pas une architecture complète sans discussion. Signale les choix qui limitent l'évolutivité. Distingue les décisions confirmées, les orientations et les idées futures. Préserve les pistes écartées avec leurs raisons. Je garde la main sur le code. Commence par vérifier où j'en suis dans l'installation et la prise en main de Godot.

## 10. Prochaine décision ouverte

Au moment de commencer le développement, confirmer les conditions d'export Web de la version précise de Godot installée, puis réaliser un écran `Control` minimal. Le nombre de tentatives, les coûts d'indices, le score initial et la fin exacte d'une question restent à discuter sans urgence.

---

*Mettre à jour ce document à chaque décision importante, y compris les pistes écartées et leurs motifs. Il sert de mémoire portable entre Obsidian, GitHub et les assistants IA.*
