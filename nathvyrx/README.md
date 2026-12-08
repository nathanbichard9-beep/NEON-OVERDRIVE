# NATHVYRX — prototype v0.2

Prototype d'interface web installable, isolé dans la branche `nathvyrx-prototype`. La branche principale du jeu NEON OVERDRIVE n'est pas modifiée.

## Inclus
- Interface responsive sombre / néon.
- Conversation avec historique conservé dans le stockage local du navigateur.
- Intégration expérimentale de WebLLM pour exécuter un modèle dans le navigateur avec WebGPU.
- Modèle par défaut : `Qwen2.5-0.5B-Instruct-q4f32_1-MLC`.
- Génération progressive des réponses.

## Limites importantes
- Le modèle n'est pas hébergé par NATHVYRX : WebLLM télécharge le moteur et les fichiers du modèle depuis des services externes lors du premier chargement. Prévoir environ 1 Go de téléchargement pour cette variante.
- Une fois le modèle chargé et mis en cache, l'inférence et le traitement des messages se font localement dans le navigateur; aucun service d'API de conversation n'est appelé par l'application.
- WebGPU doit être disponible et correctement pris en charge par le navigateur et le GPU. La présence de `navigator.gpu` ne garantit pas que le modèle démarrera.
- Compatibilité, vitesse, mémoire et chauffe ne sont pas encore vérifiées sur un Samsung Galaxy S22 Ultra Exynos 2200. Un échec sur ce téléphone reste possible.
- Le stockage local du navigateur peut être effacé par le système ou par l'utilisateur. Ce prototype n'est pas une sauvegarde permanente.
- Pour une utilisation PWA, servir le dossier depuis HTTPS ou localhost.

## Lancer
Publier ce dossier sur un hébergement HTTPS, puis ouvrir `nathvyrx/`. Appuyer sur « Charger le cerveau IA » et attendre la fin du téléchargement initial. Laisser la page ouverte pendant le chargement.
