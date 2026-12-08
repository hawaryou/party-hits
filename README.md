# Party Hits Duel
Compagnon indépendant pour les cartes physiques QR Music Game. Deux joueurs, un téléphone, sans compte ni serveur.

## Publication GitHub Pages
1. Créer un dépôt public `party-hits` sur GitHub.
2. Déposer `index.html` à la racine de la branche `main` et valider le commit.
3. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save.
4. Ouvrir l'adresse fournie par GitHub Pages, en HTTPS, pour utiliser la caméra.

## Jouer
Le DJ scanne la carte ou lance la musique séparément. Le lien externe ouvre le lecteur officiel ; aucun accès à une API musicale ni lecture intégrée. Lorsque la musique joue, démarrer le chrono. L'autre joueur donne ses réponses oralement. Le DJ coche les bonnes réponses d'après la carte physique. Les rôles s'inversent. La partie est sauvegardée localement. Les liens QR HTTPS sont acceptés, et les liens externes hors Spotify demandent confirmation.

Le scanner utilise BarcodeDetector lorsqu'il est disponible et jsQR 1.4.0 via CDN en secours. Une connexion Internet est nécessaire pour charger le lecteur de secours et la musique. La validation de la caméra et du comportement de Spotify nécessite une carte physique et un téléphone.
