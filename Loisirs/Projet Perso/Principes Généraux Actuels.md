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
3. Une mauvaise réponse révèle l'indice suivant ; une demande volontaire fait de même.
4. Les indices sont progressivement plus révélateurs.
5. Après le dernier indice, une ultime tentative est possible.
6. Si la réponse reste incorrecte, révéler la solution et terminer la question.
7. Permettre de passer à la question suivante.

Le nombre exact d'indices/tentatives n'est **pas encore fixé**. Le score et les pénalités liés aux indices sont envisagés **pour plus tard**, pas pour la première validation du concept.

### Réponses acceptées

Prévoir, à terme, un titre canonique et des variantes/alias acceptés. Commencer par une comparaison simple et déterministe (casse et espaces normalisés), sans dépendre d'une IA pour corriger les réponses. Les règles précises restent à définir.

## 3. Modèle conceptuel provisoire

- **Jeu vidéo / fiche encyclopédique (`Game`)** : titre, alias, année de sortie initiale, genre(s), développeur(s), éditeur(s), plateforme(s) d'origine, personnages, etc.
- **Question (`Question`)** : référence au jeu, image, catégorie d'image et suite ordonnée d'indices.

Une fiche de jeu peut être réutilisée dans plusieurs questions. Les indices peuvent s'appuyer sur les caractéristiques du jeu, mais leur **choix et leur ordre** devraient initialement être maîtrisés manuellement : la difficulté varie selon le jeu.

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
| Indices | Décidé | Progressifs ; erreur ou demande volontaire révèle le suivant |
| Fin de question | Décidé | Dernière tentative après dernier indice, puis solution |
| Questions quotidiennes | Reporté | Pas nécessaire pour tester le concept |
| Score, XP, profil RPG | Reporté | Possibilités futures |
| Stockage des données | Ouvert | Godot Resources, JSON, classes C# à comparer |
| Publication | Ouvert | Projet d'abord local et personnel |

---

*Mettre ce document à jour après chaque décision importante. Il sert de contexte portable, pas de spécification figée.*
