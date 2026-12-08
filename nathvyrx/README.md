# NATHVYRX — prototype v0.1

Prototype d'interface web installable, séparé du jeu NEON OVERDRIVE par la branche `nathvyrx-prototype`.

## Inclus
- Interface responsive sombre / néon.
- Zone de discussion.
- Historique conservé dans le stockage local du navigateur.
- Manifest PWA et service worker pour la mise en cache hors ligne après première visite.

## Limite importante
Le moteur IA local n'est **pas encore intégré**. Les réponses affichées après l'envoi sont des messages de statut, pas des réponses générées par un modèle. Aucun appel à une API externe n'est effectué.

## Suite
Tester l'interface sur le Samsung Galaxy S22 Ultra, puis choisir et intégrer un moteur et un modèle quantifié compatibles avec Android / navigateur mobile. La compatibilité WebGPU et la mémoire disponible devront être mesurées sur l'appareil réel.

## Lancer
Servir ce dossier depuis une origine HTTPS ou localhost. Ouvrir `index.html` directement ne permet pas d'activer toutes les fonctions PWA.
