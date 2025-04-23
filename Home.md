## Informations sur l'environnement et l'application
### Nom
SensorQuiz

### Description
SensorQuiz est une application Android qui propose des quiz interactifs, en utilisant des capteurs afin de répondre aux questions.
SensorQuiz propose un mode multijoueur afin d'affronter ses amis.

### Environnement de développement
* **Target SDK** : 35
* **Type Emulateur** : Téléphone
* **Emulateur** : Pixel 8 API 35
* **Dimension Ecran** : 6.17 pouces, 1080x2400, 420dpi
* **Orientation Ecran** : Portrait

## Avancement
### Fait
* Structure de l'application :
  * Navigation basic entre les différents écrans (Menu, Settings, Theme, Localisation, Question, Results, Lobby).
  * Utilisation de TopAppBar pour la barre d'application.
  * Utilisation de LinearProgressIndicator pour la barre de progression.
* Écrans :
  * Écran Menu : Implémenté avec des boutons pour naviguer vers d'autres écrans.
  * Écran Settings : Partie graphique implémenté.
  * Écran Theme : Partie graphique implémenté.
  * Écran Question : Implémenté.
  * Écran Results : Solo et multijoueur implémenté.
  * Écran MultiplayerMenu : Implémenté.
  * Écran Lobby : Implémenté.
* Composants :
  * SensorQuizTopAppBar : Composant réutilisable pour la barre d'application.
  * Gestion de la navigation "back".
  * Gestion du bouton "Settings".
* ViewModel:
  * Implémenté
* Multijoueur :
  * Création de lobby
  * Rejoindre un lobby
  * Partage des questions
  * Partage des résultats
* Questions : 
  * Vérification de la réponse
  * Actualisation du score et des statistiques
  * Utilisation des capteurs pours répondre (pencher et secouer)
  * Gestion de la barre de progression pour les question.
* Gestion des capteurs :
  * Logique pour utiliser les capteurs.
  * Gestion du cycle de vie
* Améliorations :
  * Ajouter des animations de réponse.
* Gestion des données :
  * Utilisation de Firebase pour gerer les lobby et le partage des question / scores pour le lobby
  * Implémenter la gestion des données (questions, réponses, scores, préférences, statistiques, badges).

### A Faire
* Contenu des écrans :
  * Settings : Sauvegarde des préférences
  * Lobby : Sauvegarde des paramètre de la partie
  * Theme : Sauvegarde du choix de la catégorie
* Gestion des données :
  * Implémenter la sauvegarde des préférences avec SharedPreferences).
* Gestion des capteurs :
  * Vérification de l'accès au capteurs.
* Améliorations :
  * Ajouter et utiliser un thème personnalisé.

## Modification
* Localisation:
  * Nous avons décider finalement de ne pas faire de question
* Badges:
  * Nous avons décider de ne pas implémenter les badges 