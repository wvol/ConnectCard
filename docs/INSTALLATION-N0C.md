# Installer ConnectCard sous itsup-dz.com/ConnectCard

 **Mise à jour 2.7.0** — Lire RAPPORT-SECURITE.md avant installation. Node.js 24.7 minimum. Conservez la configuration privée existante. Préparez une application TOTP pour la première connexion administrateur.
Ce paquet contient le fichier de démarrage Passenger `demarrage-n0c.cjs`. Il publie ConnectCard sous `/ConnectCard` et laisse le site de l’entreprise à la racine du domaine.

1. Dans n0c, ouvrez **Langages → Node.js → Modifier** sur l’application qui affiche « It works! » sous `/ConnectCard`. Contrôlez les quatre champs.

   | Champ | Valeur |
   | --- | --- |
   | Répertoire d’application | `/home/ymjgfexw/ConnectCard`. Si n0c préremplit `/home/ymjgfexw/`, saisissez seulement `ConnectCard`. |
   | Domaine | `itsup-dz.com` |
   | Chemin URL | `/ConnectCard` |
   | Fichier de démarrage | `demarrage-n0c.cjs` |
   | Version et mode | Node.js 24, Production |

2. Dans le **gestionnaire de fichiers**, téléversez et extrayez le ZIP dans ce répertoire d’application. Si n0c a créé un `app.js` d’exemple, remplacez-le par celui du ZIP. Le `package.json`, `server.js`, `app.js` et le dossier `public` doivent être au même niveau. Le dossier du site de présentation, généralement `public_html`, reste en place.

3. Copiez le modèle `connectcard.env.example` à l’emplacement **`/home/ymjgfexw/connectcard.env`**, à côté du dossier ConnectCard. Pour créer l’administrateur sans attendre un e-mail, décommentez `ADMIN_INITIAL_PASSWORD` et renseignez un mot de passe unique d’au moins 16 caractères. Après la première connexion réussie, retirez cette ligne du fichier privé. Un compte déjà créé conserve son mot de passe. Pour activer les e-mails, renseignez aussi la clé Resend et l’adresse d’expédition vérifiée. Ce fichier doit rester privé et hors du dossier public. Par défaut, l’application crée sa base dans `/home/ymjgfexw/connectcard-data/connectcard.sqlite`. Pour reprendre une base existante, choisissez son chemin via `DB_FILE` avant le démarrage.

4. Dans n0c, cliquez sur **Installer module NPM**, puis **Redémarrer**. Ouvrez **https://itsup-dz.com/ConnectCard**. Sur une base neuve, connectez-vous avec `admin@itsup-dz.com` et le mot de passe initial choisi. Si vous avez uniquement configuré Resend, l’administrateur reçoit son accès par e-mail.

Si « It works! » reste affiché, vérifiez le répertoire d’application et le fichier sélectionné dans n0c. En cas d’erreur 500 ou 503, consultez le journal Passenger et vérifiez la configuration Resend. La documentation n0c est disponible sur https://kb.n0c.com/knowledge-base/gestion-des-applications-node-js/.

## Rediriger les variantes de l’adresse ConnectCard

Dans le gestionnaire de fichiers n0c, ouvrez le fichier `public_html/.htaccess` du domaine. Ajoutez les lignes suivantes **avant le bloc WordPress**, en conservant le reste du fichier et le montage Passenger sur `/ConnectCard`.

```apache
RewriteEngine On
RewriteCond %{REQUEST_URI} !^/ConnectCard(?:/|$)
RewriteRule ^connectcard(?:/(.*))?$ /ConnectCard/$1 [NC,R=308,L]
```

Les variantes `/connectCard/`, `/Connectcard/` et `/connectcard/` redirigent vers `/ConnectCard/` avant d’atteindre WordPress et Rank Math. La règle conserve les sous-pages et leur chaîne de paramètres. Vérifiez par exemple que `/connectcard/connexion?lang=fr` redirige vers `/ConnectCard/connexion?lang=fr`, que la destination répond et que le site à la racine reste accessible.

## Diagnostic de démarrage

Pour un test temporaire, sélectionnez `diagnostic-n0c.cjs` comme fichier de démarrage dans n0c et redémarrez. Ouvrez https://itsup-dz.com/ConnectCard/?cc_debug=1. Dans le gestionnaire de fichiers, ouvrez `connectcard-demarrage.log` au même niveau que `public_html`. Le journal liste les étapes du démarrage et, pour cette requête de test, le chemin reçu sans paramètres. Il ne journalise aucune valeur sensible de configuration.

La dernière étape et la ligne « ÉCHEC » indiquent l’étape interrompue. Si le journal est absent après la visite, cherchez l’identifiant d’erreur affiché par Passenger dans le journal n0c, car le démarrage peut avoir échoué avant l’exécution du script. Après le diagnostic, resélectionnez `demarrage-n0c.cjs` et redémarrez.


## Mettre à jour une instance existante

Extrayez l’archive de mise à jour à la racine du dossier d’application, normalement `/home/ymjgfexw/ConnectCard`. Conservez le fichier privé `/home/ymjgfexw/connectcard.env` et la base SQLite de production. Dans n0c, cliquez sur **Installer module NPM**, puis **Redémarrer**. Les migrations SQLite s’appliquent au redémarrage. Le paquet inclut Nodemailer dans `vendor/nodemailer` pour les instances configurées en SMTP.

Le transport SMTP utilise `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER` et `SMTP_PASSWORD`. Avec Resend, laissez `SMTP_HOST` non renseigné et définissez `RESEND_API_KEY` et `VERIFY_FROM`. Dans l’administration, l’écran **Notifications** indique si une configuration est détectée et permet de suivre les tentatives.

## Activation des cartes reçues

Une fois le paiement confirmé, la première ouverture du lien NFC ou QR active la carte et affiche un message de bienvenue. Les suivantes affichent la fiche. Aucune connexion ni validation d’expédition n’est nécessaire. L’URL de la puce ou du QR suffit à déclencher la publication, même si elle est ouverte à distance. Vérifiez donc les coordonnées avant distribution et utilisez l’aperçu privé pour vos tests. Les liens de partage via=share ne déclenchent pas l’activation.

## Fichiers des blocs de profil

Les fichiers sont stockés dans la base SQLite. Incluez cette base dans vos sauvegardes. Les limites sont de **4 Mo pour une image, 8 Mo pour un PDF et 20 Mo pour une vidéo**. Si l’hébergeur applique une limite inférieure aux requêtes de téléversement, adaptez-la pour la route `/api/profile-media` sous le chemin de l’application.

## Régions des visiteurs

ConnectCard estime la région en Algérie et le pays à l’international avec des bases DB-IP intégrées. Une installation directe utilise l’adresse de la connexion. Sous Passenger, l’application peut aussi utiliser l’adresse ajoutée par le proxy local dans `X-Forwarded-For`. Le proxy doit ajouter l’adresse du pair ou écraser l’en-tête. Si votre hébergement ne le fait pas, utilisez `ANALYTICS_TRUST_PROXY=0` et configurez Apache via `mod_headers` pour écraser un en-tête dédié.

```apache
RequestHeader set X-ConnectCard-Visitor-IP "expr=%{REMOTE_ADDR}"
```

Définissez ensuite `ANALYTICS_IP_HEADER=X-ConnectCard-Visitor-IP` dans la configuration privée et redémarrez l’application. Si Apache est derrière un CDN ou un autre proxy, demandez à l’hébergeur de configurer la résolution de l’IP réelle côté Apache ou d’exposer des en-têtes de géolocalisation fiables. Les variables `ANALYTICS_COUNTRY_HEADER`, `ANALYTICS_REGION_HEADER` et `ANALYTICS_CITY_HEADER` permettent d’utiliser ces en-têtes, y compris pour les visites hors d’Algérie. Le proxy doit écraser ces valeurs avant chaque requête.

Hors Passenger, `ANALYTICS_TRUST_PROXY=1` active la lecture de `X-Forwarded-For` lorsque la connexion vient d’un proxy local de confiance.

Les statistiques enregistrent la zone estimée pour les nouvelles consultations. Les anciennes lignes dont la région est inconnue resteront dans cet état. Données de géolocalisation IP par [DB-IP](https://db-ip.com/), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Mise à jour et alertes sur téléphone

1. Sauvegardez le dossier de l’application, la configuration privée et la base SQLite avant la mise à jour. Pour une sauvegarde cohérente, utilisez la commande SQLite `.backup` ou arrêtez le serveur avant de copier la base et ses fichiers associés.
2. Extrayez `connectcard-3.6.4.zip` dans le répertoire de l’application. Vérifiez que `workspace-events.cjs` se trouve à côté de `server.js`. Conservez la configuration privée et le chemin de la base existante.
3. Sous Node.js 24 dans n0c, lancez **Installer les modules NPM** puis **Redémarrer**. Cette version utilise `web-push`. Le premier démarrage ajoute les tables de suivi et crée les clés VAPID dans la base. Gardez la base privée pour protéger les clés et conservez-la lors des futures mises à jour. Le contact VAPID par défaut est `mailto:admin@itsup-dz.com`. Vous pouvez le remplacer dans le fichier privé avec `VAPID_SUBJECT=mailto:contact@votre-domaine.dz`.
4. Si la page de vente passe par WordPress, mettez aussi à jour l’extension à partir de `connectcard-accueil-1.4.4.zip`. Purgez le cache des pages du site. Ne mettez jamais les réponses de `/ConnectCard/api/` en cache. Laissez passer les requêtes `/api/live` pendant au moins 20 secondes. Le serveur répond au changement ou après 15 secondes et le client renouvelle la requête.
5. Sur téléphone, ouvrez la plateforme en HTTPS dans Chrome, Samsung Internet ou Safari. Le bouton d’installation lance la demande du navigateur ou indique le chemin dans son menu. Sur iPhone ou iPad, ajoutez le site à l’écran d’accueil et lancez-le depuis son icône (iOS ou iPadOS 16.4 ou ultérieur).
6. Lors de la première connexion sur mobile, cochez **Activer les notifications** si vous le souhaitez, puis touchez **Confirmer mes choix** et accordez l’autorisation sur le téléphone. Ce choix est facultatif. Vous pouvez aussi utiliser la cloche et choisir **Activer** avant la première activation. Répétez sur chaque appareil. La déconnexion explicite désactive les envois vers cet appareil. La consultation des alertes et les mises à jour dans la plateforme restent disponibles sans permission système.

Pour vérifier, ouvrez une commande de test sur le téléphone du client. Changez son statut depuis un autre compte administrateur. Vérifiez la mise à jour sans recharger, puis passez l’application en arrière-plan et testez un second changement. La livraison des notifications dépend des services push du navigateur, des réglages du téléphone et de l’accès HTTPS sortant du serveur. Le processus Node traite la file d’envoi. Une mise en veille de l’hébergement peut retarder les tentatives suivantes jusqu’au réveil. La cloche présente les 30 dernières alertes des 30 derniers jours.

Pour revenir en arrière, restaurez ensemble les sources, les dépendances et la sauvegarde de la base antérieures à la mise à jour. Conservez séparément les opérations reçues entre-temps.

## Modèles de cartes en 2.6.4

Enregistrez les modifications de la carte source avant de créer ou remplacer le modèle. Pour compléter un ancien modèle, choisissez la carte source puis « Enregistrer comme modèle » et « Remplacer un modèle ». Les données absentes des anciens modèles ne peuvent pas être reconstituées automatiquement.

Les coordonnées, les médias, les textes, les disponibilités et les paramètres de présentation et d’impression sont copiés. Les champs vides du nouveau modèle remplacent également ceux de la cible. Le nom du titulaire, son nom imprimé, son portrait et son service interne restent locaux. Le propriétaire, les identifiants, le statut, les statistiques et les rendez-vous existants ne sont pas transférés. Chaque copie des fichiers multimédias consomme de l’espace dans la base SQLite.

## Édition en tableau en 2.6.5

Dans Cartes et commandes, ouvrez Édition en tableau sur ordinateur avec une souris ou un pavé tactile. Cliquez sur une cellule et collez une plage Excel. Le collage suit les colonnes modifiables visibles, en ignorant le portrait, le client et l’identifiant. Faites glisser les en-têtes pour réorganiser les colonnes.

L’administration peut ajouter des lignes et doit choisir un client pour chaque nouvelle carte, créée inactive. Les clients peuvent modifier leurs propres cartes. Cliquez sur Enregistrer pour valider. Les lignes en erreur restent modifiables, les autres sont enregistrées. En cas de conflit, copiez vos changements avant de recharger la page.

## Mise à jour 2.6.6

Sauvegardez la base et les fichiers avant de remplacer les fichiers du paquet et de redémarrer Node.js. Le démarrage ajoute automatiquement le droit d’accès au tableau. Les administrateurs conservent l’accès. Pour les clients, y compris ceux de la version précédente, il est désactivé par défaut. Dans Clients, ouvrez la fiche, cochez « Autoriser l’édition en tableau sur ordinateur » et enregistrez. Le client actualise ensuite son espace. Ses cartes sont accessibles sans la colonne Client.

Un administrateur peut choisir un client non confirmé pour une nouvelle ligne. La carte est inactive et la confirmation du compte reste nécessaire.

Cliquez sur un en-tête puis maintenez Maj en cliquant sur les suivants pour ajouter des critères de tri. Les chiffres indiquent la priorité. Un clic simple revient à un critère. Dans Colonnes, choisissez À gauche, À droite ou Libre. Les positions sont mémorisées. Si la fenêtre est trop étroite, la fixation est suspendue jusqu’à ce que la place soit suffisante.

Pour un modèle enregistré, Ne pas écraser conserve les informations déjà saisies et applique la présentation. Les listes de liens et blocs renseignées sont conservées ensemble. Écraser remplace les données du modèle, même vides. Le nom, le portrait et le service interne sont toujours protégés. Annuler abandonne l’application du modèle.

## Mise à jour 2.6.7

Dans Édition en tableau, l’administration peut changer le client sur une ligne existante puis cliquer sur Enregistrer. La liste inclut tous les comptes clients non clôturés. L’attribution ne change pas le statut du compte. Une carte réservée avant premier scan ou en cours de remplacement conserve sa protection contre les transferts.

## Mise à jour 2.6.8

Sauvegardez la base SQLite et les fichiers avant installation, puis remplacez les fichiers du paquet et redémarrez Node.js. Le démarrage ajoute les colonnes de dates et la table de gestion des QR. Les dates historiques inconnues apparaissent comme indisponibles. La dernière connexion est actualisée à la connexion réussie.


Dans Cartes NFC et Édition en tableau, cochez une ou plusieurs lignes puis choisissez Activer ou Désactiver (100 cartes par action). Enregistrez les modifications de la grille avant de changer le statut. Excel et PDF suivent la recherche, le tri et les colonnes visibles. La colonne Portrait indique la présence d’une photo. Pour le PDF, choisissez Enregistrer au format PDF dans la boîte d’impression du navigateur.

Dans l’éditeur et pour les modèles appliqués en lot, ouvrez Choisir les informations à écraser et cochez les champs à remplacer. Une valeur vide peut effacer une valeur existante dans les seuls champs cochés. Le nom, le portrait et le service interne restent protégés.

## Mise à jour 2.6.9

La sélection des lignes se fait dans la première colonne fixe. La case d’en-tête sélectionne toutes les cartes visibles. Les actions groupées apparaissent au bas de la grille. Les colonnes de données conservent les préférences du compte. Aucune migration supplémentaire depuis 2.6.8.

## Mise à jour 2.6.10

Sauvegardez la base SQLite et les fichiers avant de remplacer les fichiers et de redémarrer Node.js. La table qr_design est créée automatiquement.

Dans Administration → Codes QR, sélectionnez jusqu’à 100 lignes et cliquez sur Personnaliser. Réglez le corps, le fond et les yeux avec les sélecteurs ou les valeurs hexadécimales. Le contrôle de contraste exige un rapport de 4,5 minimum. Testez le scan sur une épreuve avant impression. Les impressions existantes restent inchangées.

Les QR des cartes sont créés automatiquement. Les anciennes destinations sont conservées. Aucun changement de carte n’est proposé. Les fichiers portent l’ID visible de la carte. Un doublon dans une même archive reçoit un suffixe numérique. Les codes indépendants portent leur identifiant propre. Pour créer des QR indépendants, saisissez une ligne de texte ou une adresse web par code. Leur contenu est encodé directement et reste lisible après suppression du fichier sur la plateforme.

## Livraison automatique et accès rapide (2.8.8)

Après paiement, la première activation confirme la réception de chaque carte achetée. Le dernier scan du lot clôt la livraison et déclenche la notification habituelle. Les commandes déjà activées en 2.8.7 sont vérifiées à la prochaine ouverture NFC ou QR. Les remplacements restent à confirmer manuellement car le lien peut être commun à l’ancienne carte et à la nouvelle.

Une ouverture de l’URL directe suffit, même à distance. Ce statut ne constitue pas une preuve de remise par un transporteur. Utilisez l’aperçu privé pour tester avant remise. Pour une nouvelle commande, vérifiez le client, les coordonnées et le prix actualisé sur le récapitulatif. Le raccourci Ctrl + K (⌘ + K sur Mac) et Plus → Accès rapide sur mobile permettent de retrouver une fiche ou une commande.
