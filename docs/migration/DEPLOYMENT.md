# Déploiement et reprise

## Confirmé par la documentation des sources
Node.js 24, SQLite sur volume persistant, proxy HTTPS, chemin public `/ConnectCard`, hébergement n0c avec Passenger décrit dans les fichiers du projet. Le plugin WordPress est installé séparément sur la page de vente. Les variables documentées incluent `DEMO`, `PUBLIC_ORIGIN`, `DB_FILE`, `PORT`, `RESEND_API_KEY`, `VERIFY_FROM`, `PAYMENT_INSTRUCTIONS` et, si utilisé, les paramètres Stripe. Les valeurs et secrets ne sont pas inclus dans ce dossier.

## Procédure de travail documentée
1. Confirmer la configuration, la version en ligne et les sauvegardes. Utiliser une copie isolée pour la recette.
2. Préserver ensemble base SQLite, journaux, médias et clés privées hors du répertoire remplacé. Arrêter écritures et tâche planifiée lors de la bascule.
3. Installer l’archive complète de la plateforme et ses dépendances avec `npm ci --omit=dev`. Préparer la base avec `node demarrage-n0c.cjs --prepare` selon `DEPLOIEMENT-360.md`, puis redémarrer Passenger.
4. Vérifier connexion, fiche publique, QR/NFC, commande, sauvegardes et statistiques. Mettre ensuite à jour le plugin WordPress correspondant et purger les caches.
5. Le retour arrière dépend de l’état des écritures et des supports distribués. Ne pas écraser des transactions récentes avec une ancienne base.

## À vérifier sur l’hébergement réel
Version de Node, chemins des volumes et des médias, tâche de sauvegarde, fournisseur d’e-mail, paiements activés, CDN, droits d’accès et procédure de retour arrière. L’adresse précise et la configuration actuelle ne sont pas établies par ce dossier.
