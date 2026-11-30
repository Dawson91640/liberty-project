# Liberty Project — Prototype 0.1

Premier socle jouable du projet : quartier urbain procédural, personnage 3D capsule, caméra troisième personne, joystick tactile et rotation de caméra au doigt.

## Lancer le prototype
Le projet utilise Three.js chargé depuis un CDN. Il faut donc une connexion internet au premier lancement.

Pour tester sur iPhone :
1. Héberger le contenu de ce dossier sur un hébergement HTTPS (par exemple GitHub Pages).
2. Ouvrir l'URL HTTPS dans Safari sur l'iPhone.
3. Utiliser Partager > Sur l'écran d'accueil.
4. Lancer l'icône Liberty Project en mode paysage.

Ouvrir index.html directement depuis l'app Fichiers ne suffit pas pour installer une PWA : le service worker et le manifeste nécessitent un site HTTPS (ou localhost).

## Commandes
- Joystick à gauche : déplacer le personnage.
- Glisser sur la partie droite de l'écran : tourner la caméra.

## Limites de cette version
C'est un prototype technique, pas encore un jeu complet : la voiture est décorative, les collisions, les piétons, les missions, la police, les sauvegardes et les intérieurs ne sont pas encore implémentés.

## Prochaine étape
Version 0.2 : collisions avec les bâtiments, limites de trottoirs, animations de marche et premier véhicule conduisible.
