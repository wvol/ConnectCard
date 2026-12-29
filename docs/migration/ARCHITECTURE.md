# Architecture

## Confirmé dans les sources locales
Application Node.js 24 servie par `server.js`, données SQLite, interface HTML, CSS et JavaScript sous `public/`. Dépendances directes dans `package.json` et `package-lock.json` avec @cwasm/webp, image-size, jpeg-js, otpauth, pngjs, qrcode et web-push. `evolution/` contient schéma, fonctions, production et contacts. `security/` gère l’authentification. `backup/` gère les copies. `tests/` contient des essais Node et Chromium. `demarrage-n0c.cjs` prépare et démarre l’application sur l’hébergement documenté. `public/connectcard-sw.js` est le service worker.

L’extension WordPress distincte `connectcard-accueil/` contient le PHP, `accueil.html`, `accueil.js` et les ressources de l’accueil. Elle sert le premier écran et renvoie aux interactions de l’application sous `/ConnectCard`. L’accueil est aussi rendu par la plateforme. Toute modification visuelle de l’accueil doit donc être reportée dans l’extension.

Le schéma comprend comptes, cartes, commandes, événements de consultation, supports NFC et QR, comptes de test et sauvegardes. Les profils existants disposent de modèles, dont Aster ajouté en 3.6.0. L’historique local décrit Aster comme le 21ᵉ modèle.

## Hypothèses à contrôler
Le code documente Passenger, n0c, un proxy HTTPS, Resend et Stripe optionnel. La configuration effective du service en production n’a pas été inspectée.
