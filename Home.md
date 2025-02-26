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
  * Écran Localisation : Partie graphique implémenté.
  * Écran Question : Partie graphique implémenté pour un type de question.
  * Écran Results : Partie graphique implémenté pour le mode solo.
  * Écran MultiplayerMenu : Partie graphique implémenté.
  * Écran Lobby : Partie graphique implémenté.
* Composants :
  * SensorQuizTopAppBar : Composant réutilisable pour la barre d'application.
  * Gestion de la navigation "back".
  * Gestion du bouton "Settings".
  * Gestion de la barre de progression pour les question.

### A Faire
* ViewModel:
  * Création des uiState
  * Création du viewModel
  * Implémentation du viewModel
  * Création des statistiques
* Multijoueur :
  * Création de lobby
  * Rejoindre un lobby
  * Partage des questions
  * Partage des résultats
* Contenu des écrans :
  * Settings : Sauvegarde des préférences
  * Lobby : Sauvegarde des paramètre de la partie
  * Questions : 
    * Vérification de la réponse
    * Actualisation du score et des statistiques
    * Implémentation des question capteurs
    * Utilisation des capteurs pours répondre (pencher et secouer)
  * Theme : Sauvegarde du choix de la catégorie
  * Localisation : Sauvegarde du choix de l'utilisation de la localisation
  * Badges : Ajout d'une page de badges
  * Écran Results pour le multijoueur
* Gestion des données :
  * Implémenter la gestion des données (questions, réponses, scores, préférences, statistiques, badges).
  * Utiliser un stockage de données locale.
* Gestion des capteurs :
  * Implémenter la logique pour utiliser les capteurs.
  * Vérification de l'accès au capteurs.
* Améliorations :
  * Ajouter et utiliser un thème personnalisé (colorScheme, typography, shape).
  * Ajouter des animations et des transitions.

## Modification
Aucune modification lier a la présentation n'est prévue