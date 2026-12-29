# ConnectCard 3.6.4

Pour passer des versions antérieures à la 3.6.4, consultez DEPLOIEMENT-360.md et NOTES-360.md. Installez ensuite le plugin WordPress ConnectCard Accueil 1.4.4 si vous utilisez la page de vente sur WordPress.

Plateforme de commande et de gestion de cartes de visite NFC. Node.js 24, SQLite et interface web en français.

## Démarrer en local

Utilisez Node.js 24. Pour une base vierge, prévoyez un mot de passe initial unique de 16 caractères minimum dans ADMIN_INITIAL_PASSWORD ou configurez l’envoi de courriels. Conservez les données de test dans une base isolée.

```sh
npm ci
npm start
```

Ouvrir http://localhost:3000. Le portail donne accès aux écrans de connexion et d’inscription. La démonstration publique explique le geste de partage.

## Fiches et validation des comptes

L’inscription demande une adresse e-mail et un mot de passe. Le lien d’usage unique expire après 24 heures. Une fois l’adresse confirmée, l’administrateur ouvre **Clients → Gérer → Valider le compte**. Les nouveaux clients peuvent se connecter après cette validation. Un compte créé directement par l’administration est utilisable immédiatement. Les comptes déjà actifs restent accessibles lors de la mise à jour de la base.

En production, déclarer une adresse d’expédition sur un domaine vérifié chez Resend et renseigner les variables indiquées ci-dessous.

La fiche peut afficher une image de couverture et un portrait. L’éditeur propose jusqu’à trois téléphones ajoutés à la demande. La fiche utilise une seule famille de boutons. L’éditeur conserve la personnalisation des couleurs, des icônes et de l’ordre des liens. Le portrait et les actions sont centrés. Le nom accessible d’un lien est déduit de son adresse ou de son icône, sans champ de libellé manuel. La zone de couverture ne contient pas le nom de l’entreprise.

Le tableau de bord affiche les cartes établies, les fiches actives, les vues et les clics des 30 derniers jours. Le registre admin expose les actions Modifier, Signaler et Supprimer. Le signalement garde un motif privé dans l’administration et la carte reste accessible selon son propre statut de publication.

Dans l’onglet **Identité et contacts**, WhatsApp peut être activé pour chaque numéro international. Sur la fiche, le bouton WhatsApp partage la ligne du numéro avec l’action Appeler. Les raccourcis et les réseaux sociaux affichent jusqu’à trois boutons par ligne. L’éditeur accepte un domaine seul, une adresse commençant par www. ou une URL HTTP/HTTPS. Les mobiles algériens à dix chiffres commençant par 05, 06 ou 07 sont convertis au format +213 pour l’appel, WhatsApp et la vCard.

### Récupérer l’accès

Sur la page de connexion, **Mot de passe oublié ?** et **Renvoyer la confirmation** demandent uniquement l’adresse e-mail. En production, les liens sont envoyés via Resend. Le lien de réinitialisation expire au bout de 30 minutes et ne fonctionne qu’une seule fois. Le changement invalide les anciennes sessions. La démo affiche le parcours de demande sans envoyer ni révéler de lien de récupération.

## Commandes

Les cartes physiques sont blanches. Le client choisit un modèle imprimé, un logo ou un visuel complet. Après confirmation du paiement, chaque exemplaire reçoit une fiche distincte avec son QR et son lien NFC. Une fiche active est consultable avec son lien et servie avec une directive `noindex`.

La page publique affiche uniquement le prix unitaire. Le barème est configurable dans l’administration. Les remises se calculent à la commande selon la quantité choisie.

Le prix catalogue par défaut est de 5 800 DA HT. Il n’y a aucun abonnement ni frais supplémentaires. Le remplacement à 1 500 DA HT inclut l’envoi d’une nouvelle carte et conserve le profil, le QR et l’URL existants. Il peut suspendre temporairement la fiche. L’administrateur peut marquer une commande payée comme expédiée.

## Déployer

Démarrer avec Node.js 24 derrière un proxy HTTPS. Utiliser un domaine stable et un volume persistant pour SQLite.

| Variable | Usage |
| --- | --- |
| `DEMO` | `0` pour la production |
| `PUBLIC_ORIGIN` | Origine de publication HTTPS, sans chemin |
| `DB_FILE` | Chemin persistant de la base SQLite. Utiliser une base distincte de la démonstration |
| `PORT` | 3000 par défaut |
| `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` | Activation de Stripe en présence de `PUBLIC_ORIGIN` |
| `RESEND_API_KEY`, `VERIFY_FROM` | Clé d’envoi Resend et adresse d’expédition vérifiée pour les confirmations d’e-mail. Configurer aussi `PUBLIC_ORIGIN` |
| `PAYMENT_INSTRUCTIONS` | Consignes affichées si les paiements sont validés manuellement |
| `ANALYTICS_COUNTRY_HEADER`, `ANALYTICS_REGION_HEADER` | Noms des en-têtes géographiques injectés par le proxy de confiance |

Au premier démarrage en production, le compte `admin@itsup-dz.com` est créé avec un mot de passe aléatoire envoyé à cette adresse via Resend. Si l’envoi échoue, la création est annulée et le service signale l’erreur au démarrage. Une base qui possède déjà un administrateur conserve ses accès. Le réglage **Mon profil** permet de modifier le mot de passe ou l’adresse de connexion et de notification. Une nouvelle adresse est activée après confirmation. Les demandes de validation et les événements de commande sont notifiés à l’administration. Les clients reçoivent la décision et les mises à jour de leur commande sur leur adresse confirmée.

La vCard contient les coordonnées publiées, la présentation, les liens, les réseaux sociaux, les liens Maps et WhatsApp. Le portrait est intégré avec la propriété PHOTO. La couverture est intégrée dans une propriété d’extension que certains carnets d’adresses ignorent. Les images de fiche nouvellement chargées sont exportées en JPEG.

Activer `checkout.session.completed` et `checkout.session.async_payment_succeeded` sur `/api/stripe/webhook`. Vérifier la prise en charge du DZD et exécuter une transaction de test sur le compte marchand avant ouverture. En production sans Stripe, un administrateur confirme le règlement manuel. Configurer une limitation des tentatives d’accès et supprimer les en-têtes géographiques entrants avant d’injecter les valeurs de confiance.

Les statistiques estiment les appareils par navigateur et enregistrent les clics d’appel. Les régions restent indéterminées sans données géographiques du proxy. L’écriture NFC est disponible dans les navigateurs Web NFC compatibles, via le menu de partage. Les QR codes SVG encodent l’URL de la fiche et restent téléchargeables.

## Sauvegarder

L’archive contient le code et le verrou des dépendances. Conserver cette archive ou pousser les sources vers un dépôt sous votre contrôle. Les cartes, comptes, commandes, sessions et statistiques sont dans la base SQLite. Sauvegarder ce fichier séparément avec l’outil de sauvegarde SQLite ou après arrêt du service, et conserver les sauvegardes dans un emplacement privé. Le fichier contient des données personnelles et des identifiants de session.

Photos de démonstration issues d’Unsplash ([portrait](https://images.unsplash.com/photo-1580489944761-15a19d654956), [bureau](https://images.unsplash.com/photo-1497366754035-f200968a6e72)).
