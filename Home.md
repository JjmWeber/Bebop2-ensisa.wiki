Welcome to the Bebop2-ensisa wiki!

## Journal de bord

# 16/09/2016 Réunion n°1 

Ordre du jour : Discussion générale sur le projet

- Not Swing
- Appli Android pour contrôler le drone + Appli JAVA pour le traitement lourd
- Créer une librairie de commandes
- Pattern MVC
- Librairies UNIX
- Commandes WiFi
- Dessiner le parcours avec les coordonnées GPS
- Priorité : Commandes de base

# 23/09/2016 Réunion n°2

- Appli Android : flux vidéo + affichage des données des capteurs
- Appli JAVA : traitements lourds, possibilité de créer des parcours GPS

# 29/09/2016 Réunion n°3

- @override les commandes de la télécommande
- API pour systèmes fixes
- Chercher d'autres projets sur le net
- Programmer des commandes prédéfinies

# 06/10/2016

Création du PowerPoint

# 07/10/2016 Réunion n°4

- Rajouter l'extension des photos panoramiques dans le PowerPoint

Mise à jour du PowerPoint

# 14/10/2016 Réunion n°5

- Première étape : Parvenir à se connecter au drone via l'application Android

Projet Android créé, màj sur GitHub

# 21/10/2016 Réunion n°6

- Passer par la télécommande pour se connecter
- Penser au feedback

Méthode de connexion créée, à tester (connexion par la télécommande?)

# 03/12/2016 Compte rendu de séance

Les principales fonctions ont été implémentées, à savoir:

- Connexion à un device
- Gestion du téléchargement des photos et vidéos
- Décollage/Atterrissage
- Contrôle multi-directionnel
- Affichage de la batterie du ou des device(s)
- Affichage de l'altitude du drone
- Affichage de la vitesse du drone
- Affichage de l'horizon artificiel
- Fonction Home
- Fonction Emergency
- Fonctions de flips (front, back, left, right)
- Enregistrement vidéo
- Prise de photo

Les IHM ont également été retravaillées et sont désormais bien plus propres.

Il reste cependant quelques détails à régler :

- Tester les contrôles via les joysticks
- Prendre en compte les vitesses en Y et Z pour l'affichage de la vitesse du drone
- Rendre l'horizon artificiel plus stable
- Adapter les fonctions du mode pilotage par téléphone pour le mode pilotage par SkyController 2

La prochaine étape sera de contrôler la rotation de la caméra sur Y, qui est pour le moment gérée par le drone qui la veut forcément horizontale.

# 26/01/2017 Compte rendu de séance

Fonctionnalités ajoutées et détails réglés depuis le dernier compte rendu :

- Gestion des paramètres
- Gestion des joysticks
- Fonction panorama
- Fonction Emergency plus sûre
- Horizon artificiel adouci
- Joysticks mieux gérés
- Affichage de la vitesse corrigé

Le contrôle de la caméra a été abandonné car le SDK de Parrot ne le permet pas (pour le moment).

Il reste donc à voir pour la gestion du GPS.