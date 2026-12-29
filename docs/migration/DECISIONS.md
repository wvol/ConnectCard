# Décisions et raisons

- Une fiche conserve ses URL et son QR lors des modifications courantes. Les liens physiques déjà distribués doivent continuer de fonctionner.
- WordPress sert la page de vente et ses ressources initiales. L’application Node sert l’API et les interactions. Les deux accueils doivent rester synchronisés.
- La grille des remises reste dans la commande et l’administration. La page publique montre le tarif de base et une mention discrète.
- Les consultations ne dépendent plus d’une confirmation manuelle de remise. Les comptes marqués comme tests restent exclus des statistiques réelles.
- Les anciennes restrictions de visibilité des coordonnées restent respectées même après suppression du menu « Vitrine et confidentialité », pour éviter leur exposition accidentelle.
- L’interface conserve « Transférer vers un autre compte » et « Suspendre la fiche ou remplacer la carte ». Les commandes en double ont été retirées.
- L’installation peut être proposée à la connexion. Le bouton reste dans la barre supérieure. La demande native dépend du navigateur et d’un clic.
- Les animations tiennent compte de `prefers-reduced-motion`. La carte principale et l’onde NFC sont conservées. Les cartes décoratives flottantes de 3.6.3 ont été abandonnées en 3.6.4 après retour visuel négatif.
- Les réinitialisations de mesures créent une copie vérifiée avant modification et ne visent que les comptes de test.

Les motivations sont tirées des demandes et des corrections visibles. Ne pas réintroduire une fonction abandonnée sans nouvelle demande.
