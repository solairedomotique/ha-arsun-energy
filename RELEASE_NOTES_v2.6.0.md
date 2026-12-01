# ARSUN Energy 2.6.0

## Nouveautés et corrections
- Correction du double écouteur des compteurs énergétiques EDF.
- Ajout des compteurs kWh de recharge et de décharge de la batterie.
- Convention batterie : puissance négative = recharge ; puissance positive = décharge.
- Ajout de la part batterie dans l'estimation énergétique des deux sorties cumulus.
- Nouveaux compteurs solaire direct et batterie par sortie, en plus de la part réseau.
- Les anciens compteurs « solaire » sont conservés sous le nom « hors réseau (solaire + batterie) » pour préserver leur historique qui ne distinguait pas ces deux origines. Les nouveaux compteurs solaire direct démarrent à zéro.
- Conservation de la persistance des compteurs existants des cumulus ; nouveaux compteurs batterie et solaire direct persistants.
- Descriptions des partenaires mises à jour dans le README et dans les informations de l’appareil Home Assistant (DeviceInfo).

## Méthode de calcul et limite
La puissance batterie est une mesure globale de l'installation. Sa répartition vers les cumulus est donc une estimation : la décharge batterie est attribuée proportionnellement à la puissance restante des cumulus après la part réseau, sans dépasser cette puissance. Le solde est estimé comme solaire direct. Cette estimation ne remplace pas une mesure électrique dédiée à chaque cumulus.

## Versionnement
- Version HACS / Home Assistant : `2.6.0`.
- Version affichée dans les informations de l'appareil : `2.6.0`.

## Publication GitHub
- Remplacer le contenu de la branche `main` avec le contenu complet de cette archive.
- Créer un commit de publication puis une Release associée au même commit, avec le tag `v2.6.0`.
