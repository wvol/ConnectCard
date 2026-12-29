# Mise à jour ConnectCard 3.6.4 sur Passenger

1. Dans un dossier de recette privé, conserver le même chemin public, le même domaine et les mêmes clés. Couper l’envoi d’e-mails en recette. Ne jamais déployer un exemple de configuration à la place du fichier privé. Node 24 et les dépendances du fichier de verrouillage restent requis.
2. Avant la mise en ligne, arrêter les écritures et le cron. Effectuer une copie privée vérifiée de la base SQLite avec ses journaux et des clés de sauvegarde, et garder le répertoire de l’application précédente. Vérifier l’espace libre. Installer les fichiers du ZIP complet dans un nouveau répertoire, rétablir les modules npm, puis basculer Passenger en gardant la base et la configuration externes.
3. Sur n0c, lancez `npm ci --omit=dev` puis `node demarrage-n0c.cjs --prepare` depuis le dossier de l’application avec son environnement Node actif. Cette seconde commande prépare la base configurée puis se termine sans lancer de serveur. Au premier démarrage avec un changement de schéma, evolution/schema.cjs effectue une copie cohérente avec VACUUM INTO dans cc-recovery à côté de la base, permissions privées et contrôle quick_check, avant les ajouts. Si la copie échoue, arrêter la mise à jour. Aucune purge planifiée. Les dates absentes des anciennes ventes utilisent la création. Les anciennes adresses partagées sans indication de source restent ambiguës.
4. Redémarrer Node dans n0c. Conserver le fichier de démarrage `demarrage-n0c.cjs` sans argument. Contrôler le démarrage, la connexion, une fiche et les sauvegardes en recette. Réactiver la tâche Node server.js --backup-tick toutes les cinq minutes pour le premier passage de minuit à Alger et les reprises. Garder le plugin WordPress et ses adresses. Purger le cache applicatif après la bascule.
5. Retour arrière avant réouverture des écritures. Arrêter l’application et le cron. Isoler la base modifiée et ses journaux dans un répertoire privé, restaurer le code, la copie cohérente et ses clés puis redémarrer. Après réouverture, ne jamais écraser les écritures récentes. Réconcilier en recette avant toute restauration. Ne distribuer les nouvelles adresses physiques qu’après validation définitive de la version qui les dessert.

La vérification réelle des deux cartes déjà remises reste à faire par leur détenteur. Comparer les adresses lues et les sources mesurées sur une session visiteur. Ne pas verrouiller une puce avant confirmation de son adresse.

## Extension WordPress et vérifications

Déployez la plateforme avant de remplacer ConnectCard Accueil par le ZIP complet connectcard-accueil-1.4.4.zip dans WordPress. Gardez le permalien de la page de vente et le point de montage /ConnectCard. Le plugin inclut les styles et les images nécessaires au premier écran. Les changements ultérieurs de style de l’accueil devront aussi être répercutés dans l’extension.

Videz les caches de la page et du CDN. Dans une fenêtre privée, vérifiez la carte interactive, les photos et le prix de base. Vérifiez la connexion puis le devis sans valider de commande. Dans l’éditeur, essayez Aster sur une fiche de test. Les cartes existantes conservent leur modèle. Aucun réencodage NFC ou QR n’est nécessaire. Gardez les deux anciennes archives pour un retour arrière coordonné.

La version 3.6.4 ne modifie pas le schéma de la 3.5.2. La clé de double authentification, les clés des sauvegardes et la base restent sur le serveur. Ne remplacez pas connectcard.env par le fichier d’exemple. Pour revenir en arrière après publication de profils Aster, exportez d’abord les changements récents et prévoyez que l’application 3.5.2 ne connaît pas ce modèle.

## Installer la version cumulée

Utilisez directement connectcard-3.6.4.zip. Gardez le ZIP hors du répertoire public.

- Vérifier l’intégrité par unzip -t et la présence de package.json à la racine. Extraire dans un nouveau dossier applicatif privé, hors de public_html. Ne jamais servir ce dossier comme répertoire statique.
- Réutiliser l’environnement Node 24 de N0C. Lancer la restauration des dépendances dans l’interface Node ou npm ci --omit=dev dans le nouveau répertoire. Conserver le point d’entrée Passenger en place et les chemins existants. Le modèle connectcard.env.example ne contient aucune clé valide.
- Conserver DB_FILE, PUBLIC_ORIGIN, APP_BASE_PATH, le chemin des clés d’authentification et CC_BACKUP_KEYS. Conserver les réglages d’e-mail et de proxy connus. Vérifier que les dossiers privés de données, de réplication et cc-recovery sont inaccessibles par HTTP. Ne jamais régénérer une clé pour résoudre un problème de lecture d’archive.
- Les ajouts sont exécutés au démarrage par server.js, evolution/schema.cjs, evolution/production.cjs et evolution/features.cjs. Le schéma de base ajoute des colonnes et des déclencheurs de journalisation. Les modules suivants ajoutent les tables de suivi, les modes et les préférences de manière répétable. Contrôler l’espace disponible pour la copie cohérente, les images et l’historique des modifications.
- Faire les essais hors ligne avec une copie dédiée, sans transport sortant ni clé de production. Le serveur local des tests ne doit pas être exposé. Lancer node tests/integration.cjs uniquement en environnement de développement isolé. Les variantes avec navigateur nécessitent Playwright, Chromium, unzip et pdfinfo. Ces outils restent hors des dépendances de production.
- Programmer le passage toutes les cinq minutes avec le même exécutable Node, le même compte, le même dossier, la même configuration privée et le même fuseau. Le contrôle des rappels utilise cette tâche. Contrôler la première exécution et le rapport de sauvegarde du lendemain. Prévoir une alerte externe si le planificateur lui-même s’arrête.
- Les comptes d’essai sont à marquer avant mesure. Les nouvelles vues ne reconstituent pas les informations effacées auparavant. Contrôler les états livrés sur les commandes déjà ouvertes.

## Opérations sensibles

La configuration initiale de l’administration propose le second facteur par défaut et reçoit un lien unique pour définir son mot de passe. Aucun mot de passe n’est envoyé en clair. Renouveler tout mot de passe déjà visible sur une capture et révoquer les anciennes sessions. Ce paquet ne change aucun identifiant à distance.

Avant le premier lot, contrôler physiquement les deux supports déjà distribués. Pour un nouvel exemplaire, choisir une commande payée dans Commandes puis Production. Valider le bon à tirer après vérification du nom, du logo et des deux faces. Employer Chrome sur Android et une puce vierge NDEF compatible. Tester une unité avant toute série. Comparer sur le même support l’adresse relue et le lien HTTPS attendu. Ne jamais tester un verrouillage sur une carte remise. Le verrouillage définitif exige une confirmation distincte et du matériel compatible. Le support MIFARE Classic 1K varie selon le téléphone. Prévoir le QR imprimé comme solution de secours.

Si une restauration ou un retour arrière est envisagé après distribution de nouveaux supports, conserver la base et les tables cc_supports et card_public_codes de manière cohérente. Tester le routage avant toute bascule. Un ancien serveur qui ignore les nouveaux identifiants ne peut pas traiter seul les puces récemment gravées.

## Vérifier les délais après la mise à jour 3.6.4

Depuis 3.5.1, aucune évolution du schéma permanent. La sauvegarde automatique précédant une migration reste active et ne se déclenche plus pour ce simple changement de version. Si votre hébergeur ne permet pas la commande de préparation, le serveur vérifie encore la base au lancement.

Ouvrez le tableau de bord, puis vérifiez la version 3.6.4 en pied de page. Dans les outils de développement, l’onglet Réseau permet de comparer la première navigation, la session et les données. Le serveur transmet deux durées en millisecondes dans Server-Timing. Le champ startup indique la durée de lancement du processus Node, identique pendant sa durée de vie. Le champ app indique le traitement de cette requête avant sérialisation. Ces mesures excluent la mise en file chez l’hébergeur, le transport et le rendu. Un délai de première réponse nettement supérieur aux deux mesures justifie un contrôle des journaux du proxy et de Passenger. Ne communiquez aucun cookie ni adresse privée de carte.
