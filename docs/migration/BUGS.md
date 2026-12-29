# Problèmes et dette connus

## Corrigés dans la version locale
La réinitialisation des statistiques appelait une fonction présente mais non exportée par le module de services. L’export a été corrigé en 3.6.2. Les essais locaux ont couvert une carte, l’ensemble des comptes de test, les sauvegardes et la préservation des commandes réelles. Les doublons d’actions et le clignotement de navigation ont été traités dans les mises à jour locales. Les cartes décoratives flottantes ont été retirées en 3.6.4.

## Limites à contrôler
L’état de ces corrections sur la production est inconnu. Des visites historiques auparavant exclues peuvent apparaître dans les statistiques après mise à jour. Les anciens liens de partage sans indication de source ne permettent pas toujours de distinguer NFC, QR et partage. Le navigateur ne garantit ni l’installation automatique, ni la lecture NFC sur tous les appareils. Les essais locaux ne remplacent pas une vérification physique des supports distribués.

## Dette documentaire
Plusieurs anciens documents livrés avec les sources décrivent des versions précédentes. Lire en priorité la documentation 3.6.4 et le présent dossier avant de reprendre une procédure historique.
