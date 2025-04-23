## Informations sur l'environnement et l'application
### Nom
SensorQuiz

### Description
SensorQuiz est une application Android qui propose des quiz interactifs, en utilisant des capteurs afin de répondre aux questions.
SensorQuiz propose un mode multijoueur afin d'affronter ses amis.

### Bande Annonce
https://github.com/user-attachments/assets/ad12cf11-a8a1-487d-bcb2-78f1e50d9e55

### Environnement de développement
* **Target SDK** : 35
* **Type Emulateur** : Téléphone

* **Emulateur** : Pixel 8 API 35
* **Dimension Ecran** : 6.17 pouces, 1080x2400, 420dpi
* **Orientation Ecran** : Portrait

***

## Avancement
### Fait
* Structure de l'application :
  * Navigation basic entre les différents écrans (Menu, Settings, Theme, Localisation, Question, Results, Lobby).
  * Utilisation de TopAppBar pour la barre d'application.
* Écrans :
  * Écran Menu : Implémenté avec des boutons pour naviguer vers d'autres écrans.
  * Écran Settings : Implémenté.
  * Écran Theme : Implémenté.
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
  * Ajouter et utiliser un thème personnalisé.
* Gestion des données :
  * Utilisation de Firebase pour gerer les lobby et le partage des question / scores pour le lobby
  * Sauvegarde des préférences avec SharedPreferences
* Settings :
  * Sauvegarde des préférences : Pseudo et utilisation des capteurs
* Lobby :
  * Sauvegarde des paramètre de la partie : Catégorie


### A Faire
* Gestion des capteurs :
  * Vérification de l'accès au capteurs.

## Modification
* Localisation:
  * Nous avons décider finalement de ne pas faire de question
* Badges:
  * Nous avons décider de ne pas implémenter les badges 