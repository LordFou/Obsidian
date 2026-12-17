# Projet personnel : exploration de la culture vidéoludique

> Document de continuité pour reprendre le projet avec n'importe quel assistant IA. État des réflexions initiales, sans engagement sur les fonctionnalités futures.

## 1. Vision

Créer progressivement un jeu autour de la reconnaissance, de la découverte et, potentiellement, de l'exploration de l'histoire des jeux vidéo. Le premier objectif est **d'apprendre le développement de jeux** en testant une mécanique simple, pas de livrer un service en ligne.

Projet personnel, expérimental, à rythme libre, avec budget proche de zéro et préférence pour les outils libres/open source.

## 2. Prototype initial envisagé (0.1)

Une question affiche une image provenant d'un jeu vidéo. Le joueur doit retrouver le nom du jeu en **saisie libre**.

Catégories d'images possibles : carte (*map*), capture de gameplay, écran d'accueil, interface, inventaire, personnage, etc. La première version peut se limiter à quelques images choisies manuellement.

### Déroulement retenu

1. Afficher l'image, sans indice.
2. Le joueur saisit une proposition **ou demande directement un indice**.
3. Le joueur choisit librement un indice parmi les indices disponibles ; chaque indice a un coût en points.
4. La première réponse est gratuite ; chaque nouvelle tentative coûte des points.
5. Le nombre maximal de tentatives et la règle exacte de fin restent à fixer, puis la solution est révélée en cas d'échec.
6. Permettre de consulter la fiche détaillée préparée et de passer à la question suivante.

Les **principes** des coûts (indices choisis librement et tentatives supplémentaires payantes) sont retenus ; les barèmes, les limites et le calcul du score restent ouverts. Le calcul complet peut attendre une version ultérieure du prototype.

### Réponses acceptées

Prévoir, à terme, un titre canonique et des variantes/alias acceptés. Commencer par une comparaison simple et déterministe (casse et espaces normalisés), sans dépendre d'une IA pour corriger les réponses. Les règles précises restent à définir.

## 3. Modèle conceptuel provisoire

- **Jeu vidéo / fiche encyclopédique (`Game`)** : titre, alias, année de sortie initiale, genre(s), développeur(s), éditeur(s), plateforme(s) d'origine, personnages, etc.
- **Question (`Question`)** : référence au jeu, image, catégorie d’image, mode de jeu et indices disponibles avec leurs coûts.
- **Mode de jeu (`GameMode`, concept)** : règles de réponse et de validation propres à chaque type de défi.
- **Fiche publiée** : sélection éditoriale d’informations encyclopédiques à afficher au joueur, indépendante des sources externes en temps réel.

Une fiche de jeu peut être réutilisée dans plusieurs questions. Les indices peuvent s’appuyer sur les caractéristiques du jeu, mais leur **sélection et leur coût** sont contrôlés lors de la préparation de la question. Il n’y a plus d’ordre imposé de révélation.

Après la question, une fiche récapitulative du jeu est une piste intéressante, pas une obligation du prototype.

## 4. Idées futures, non engagées

- Quelques questions quotidiennes, éventuellement communes à tous les joueurs.
- Score, XP, niveaux et progression.
- Profil façon fiche de personnage RPG.
- Mesure des connaissances par genre/époque/plateforme, **distincte des préférences personnelles**.
- Indices affectant le score.
- Exploration de l'histoire du jeu vidéo : périodes, régions/salles thématiques, découvertes, collections, défis.
- Sauvegarde, comptes, classements ou fonctionnalités en ligne si un besoin réel apparaît.

**Ne pas architecturer le prototype autour de ces hypothèses.**

## 5. Orientation technique

- **Moteur privilégié : Godot avec C#/.NET**, afin d'apprendre un véritable moteur de jeu en réutilisant les acquis C#.
- Préférence pour les logiciels libres et gratuits ; pas de serveur, base de données ni hébergement requis pour le prototype.
- Git dès le début ; dépôt personnel éventuel.
- Structure de données à choisir plus tard : `Resource` Godot, JSON ou classes C# classiques. **Aucune décision définitive prise.**
- Éviter d'importer automatiquement une architecture d'application métier (repositories, injection de dépendances, Clean Architecture complète, etc.). Utiliser d'abord les conventions du moteur.
- Attention aux **droits sur les captures et images de jeux commerciaux**, notamment avant une publication ou redistribution du projet.

## 6. Principes de collaboration et de conception

- **Une étape et une décision à la fois**, sans précipitation.
- Expliquer les concepts Godot inconnus au moment où ils deviennent utiles : scènes, nœuds, arbre de scènes, signaux, ressources, contrôles UI.
- L'utilisateur garde la main sur le code et les décisions ; l'IA peut expliquer, proposer, générer des fragments ciblés et relire le code.
- Privilégier de petits jalons jouables, sans gros blocs de code incompris.
- Respecter les bonnes pratiques du moteur et séparer les responsabilités sans surarchitecture.
- **Signaler explicitement les risques d'enfermement technique** à chaque choix important :
  - ✅ choix simple et évolutif ;
  - ⚠️ compromis acceptable mais potentiellement à revoir ;
  - ❌ choix risquant de bloquer ou de compliquer une évolution.
- Distinguer ce qui est **décidé**, **proposé** et **encore ouvert**.

## 7. Profil du développeur

Développeur C#/.NET habitué aux applications métier, sans expertise particulière en développement de jeux ni connaissance préalable de Godot. Souhaite apprendre des principes éprouvés, comprendre le fonctionnement du moteur, explorer les possibilités et utiliser l'IA sans lui déléguer la maîtrise du projet. Temps de développement limité ; aucune échéance imposée.

## 8. Prochaine étape convenue

1. Installer **Godot version .NET**, le SDK .NET adapté et un éditeur C# sur le PC personnel.
2. Créer un projet vide et découvrir l'éditeur.
3. Créer une première scène, comprendre les nœuds et lancer un affichage simple.
4. Revenir progressivement au prototype de reconnaissance et à la structure des données.

Le système d'exploitation du PC personnel reste à préciser. Ne pas commencer par un long tutoriel généraliste : apprendre Godot en construisant progressivement le jeu.

## 9. Consignes à un nouvel assistant IA

« Aide-moi à développer ce jeu personnel avec Godot et C#. Je connais C# mais débute sur Godot. Avançons lentement, une étape à la fois. Explique les concepts et les compromis avant de proposer du code. Ne génère pas d'architecture complète sans discussion. Signale lorsqu'une décision risque de limiter l'évolutivité. Sépare clairement les choix confirmés des idées futures. Privilégie les outils gratuits et libres, et laisse-moi garder la maîtrise du code. Commence par vérifier où j'en suis dans l'installation et la découverte de Godot. »

## 10. Journal des décisions

| Sujet | Statut | Décision ou position actuelle |
|---|---|---|
| Nature du projet | Décidé | Projet personnel d'apprentissage, concept évolutif |
| Moteur | Orientation retenue | Godot + C#, à confirmer lors de la prise en main |
| Premier gameplay | Décidé | Reconnaissance de jeu à partir d'une image |
| Mode de réponse | Décidé | Saisie libre, pas de QCM |
| Indices | Décidé | Choisis librement par le joueur, avec coût en points |
| Fin de question | À préciser | Tentatives limitées et révélation de la solution ; limite exacte à définir |
| Questions quotidiennes | Reporté | Pas nécessaire pour tester le concept |
| Score, XP, profil RPG | Mixte | Principe de coût des indices/tentatives retenu ; barème, XP et profil reportés |
| Stockage des données | Ouvert | Godot Resources, JSON, classes C# à comparer |
| Publication | Ouvert | Projet d'abord local et personnel |

---

*Mettre ce document à jour après chaque décision importante. Il sert de contexte portable, pas de spécification figée.*

## 11. Idées écartées ou reportées : historique à conserver

Cette section conserve aussi les pistes non retenues **pour le moment**, sans les considérer comme définitivement exclues.

| Idée ou approche                                       | Statut                              | Motif / condition de réexamen                                                                          |
| ------------------------------------------------------ | ----------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Refaire Pong ou Breakout pour apprendre                | Non retenu                          | Préférence pour un prototype fondé sur une idée originale ; un exercice isolé reste possible si utile. |
| Application uniquement web                             | Non retenu à ce stade               | Volonté explicite d'apprendre un moteur de jeu et d'envisager une évolution plus ludique.              |
| QCM à quatre réponses                                  | Écarté pour la mécanique principale | Jugé trop réducteur ; la saisie libre sollicite mieux la mémoire.                                      |
| Saisie avec suggestions automatiques                   | Non retenu pour le prototype        | Complexité supplémentaire ; peut être réexaminée pour les alias ou l'ergonomie.                        |
| Questions identiques pour tous chaque jour             | Reporté                             | Intéressant à terme, mais pas nécessaire pour valider le concept.                                      |
| Calcul complet du score, XP et niveaux                 | Reporté                             | Les coûts des indices et des tentatives sont retenus en principe, mais pas encore implémentés.         |
| Profil RPG et exploration historique                   | Vision future                       | Ne pas en déduire prématurément une architecture complexe.                                             |
| Comptes, serveur, classement et base de données        | Reporté                             | Aucun besoin pour un premier prototype local.                                                          |
| Architecture métier complète / abstractions génériques | Non retenu au départ                | Suivre d'abord les conventions de Godot et refactoriser sur besoin réel.                               |
| IA chargée de vérifier les titres saisis               | Non retenu au départ                | Préférer des règles déterministes et des alias explicites, testables et gratuits.                      |
| IA exécutée localement avec Ollama                     | Piste future                        | Intéressant pour l'autonomie, mais ajoute de la complexité et dépend du matériel.                      |

### Continuité de travail et IA

Le projet est personnel. Le contexte est d'abord conservé dans un coffre **Obsidian**, avant un futur dépôt **GitHub personnel**. Ne pas dépendre du compte Microsoft professionnel pour conserver le projet ou l'historique des décisions.

Piste d'outillage IA gratuite : assistant conversationnel personnel pour la conception et l'apprentissage (par exemple ChatGPT Free), éventuellement complété par une aide dans l'éditeur (Gemini Code Assist ou GitHub Copilot Free). Ce sont des **options**, pas des décisions figées ; offres et quotas évoluent.

**Règle de maintenance :** à chaque idée refusée, différée ou remplacée, ajouter une ligne ici avec son motif et la condition éventuelle de réexamen. Ne pas supprimer les anciennes pistes sans explication.


## 12. Clarifications éditoriales et architecture cible (décisions récentes)

### Catalogue et versions

- Une fiche représente prioritairement le **jeu dans sa première version / sortie originale**.
- Portages, remakes, remasters et éditions ultérieures sont des informations secondaires, non des objets à modéliser dès le prototype. Conserver la possibilité de relations futures.
- Plusieurs questions et catégories d'images peuvent être associées à un même jeu.
- Les fiches peuvent être incomplètes : aucun besoin d'exhaustivité avant d'ajouter une question.

### Sources et préparation du contenu

- Le créateur prépare les questions dans un **espace d'administration**, envisagé dans Godot (orientation, pas engagement technique irréversible).
- Pendant cette préparation uniquement, il peut consulter **une ou plusieurs API** (IGDB, RAWG, etc.) et son **encyclopédie personnelle Obsidian**.
- Il réalise une **fusion contrôlée** : choix, compléments, corrections et provenance des données. Les valeurs multiples compatibles (ex. genres) ne doivent pas être arbitrairement écrasées ; les divergences factuelles doivent pouvoir être arbitrées.
- Il choisit personnellement les images, les indices et leurs coûts, ainsi que les informations de la **fiche détail publiée**.
- Le résultat validé est sauvegardé dans le **catalogue propre au jeu**. Le joueur consulte ce contenu publié : **aucun appel aux API ou à Obsidian pendant une partie**.
- Prévoir conceptuellement les états *brouillon*, *prêt* et *publié* ; leur implémentation reste à discuter.
- Les images de défi peuvent avoir une provenance différente des images encyclopédiques ; vérifier les droits et conditions de redistribution avant publication.

### Contributions communautaires (futur non planifié)

- Le volet communautaire est secondaire.
- À terme, les joueurs pourraient proposer images, questions, anecdotes, corrections ou liens, éventuellement après une progression suffisante.
- Distinguer conceptuellement **super-administration** (création, édition, validation et publication) et **interface de contribution joueur** (propositions soumises à validation).
- Ne pas développer maintenant comptes, rôles, modération ni stockage partagé. Un niveau d'XP ne doit pas, à lui seul, être considéré comme une autorisation technique fiable.

## 13. Nouvelles pistes de gameplay et de progression

### Deux modes de jeu distincts

1. **Identifier le titre** à partir d'une image : saisie libre du nom, alias acceptés, indices choisis librement, première tentative gratuite et suivantes payantes.
2. **Dater un jeu** à partir d'une image : le joueur propose une année de sortie. Barème et tolérance à définir (piste : points selon l'écart à l'année de première sortie).

Les deux modes peuvent réutiliser un même catalogue de jeux et éventuellement une même image, mais leurs **règles de réponse, validation et score sont différentes**. Le prototype 0.1 reste centré sur l'identification du titre ; le mode datation est une évolution souhaitée, pas encore implémentée.

### Ajustement statistique des scores (futur)

- Si une question est rarement résolue, envisager d'augmenter son score de départ.
- Si un indice déclenche très fréquemment une bonne réponse, envisager d'augmenter son coût.
- Conserver éventuellement des statistiques agrégées par question, indice et mode : tentatives, indices demandés, réussites, abandons.
- **Vigilance :** ne pas modifier les barèmes sur quelques parties seulement ; prévoir un échantillon suffisant, des bornes, des ajustements périodiques et un historique des versions de barème. Sinon, une même performance pourrait être récompensée très différemment selon la date.
- Aucune formule ni seuil statistique n'est décidé.

### Titres et caractéristiques RPG (futur)

- Attribuer des **titres** selon les jeux reconnus, les genres, les époques ou les plateformes maîtrisés.
- Pistes : spécialités de connaissance, explorateur, historien, archiviste/contributeur.
- Distinguer **activité**, **réussite / connaissance**, **préférences** et **contributions validées** : elles ne mesurent pas la même chose.
- Les intitulés, seuils et effets des titres ne sont pas décidés.

## 14. Décisions et points ouverts ajoutés

| Sujet | Statut | Position |
|---|---|---|
| Fusion des sources | Décidé conceptuellement | Fusion contrôlée en préparation, pas pendant la partie |
| Catalogue du jeu | Décidé conceptuellement | Questions et fiches publiées autonomes par rapport aux sources externes |
| Images | Décidé | Choisies par le créateur ; plusieurs images/catégories par jeu |
| Fiche détail | Décidé | Contenu éditorial préparé et sauvegardé, alimenté par API et/ou Obsidian |
| Administration dans Godot | Orientation provisoire | Souhaitée, mais aucune interface à développer pour le premier prototype |
| Deux modes | Décidé comme vision | Identification du titre et datation ; seul le premier entre dans le prototype 0.1 |
| Coût des tentatives | Décidé en principe | Première gratuite, suivantes payantes ; barème ouvert |
| Coût des indices | Décidé en principe | Indices choisis librement ; coût variable, barème ouvert |
| Score adaptatif | Idée future | Ajustement selon les résultats agrégés et l'efficacité des indices |
| Titres RPG | Idée future | Récompenses liées aux connaissances et découvertes |
| Contributions joueurs | Futur non planifié | Proposition soumise à validation, éventuellement débloquée par progression |
| Super-admin / admin joueur | Futur non planifié | Création-validation vs soumission ; autorisations à définir plus tard |

### Précaution pour le prochain assistant

Les sections anciennes peuvent contenir des formulations historiques : **les décisions les plus récentes ci-dessus prévalent**. En particulier, le mécanisme initial d'indices automatiquement révélés après chaque erreur a été **remplacé** par des indices choisis librement et payés en points. Ne pas considérer l'ancien déroulement comme actif.
