# Dashboard « Santé d'ingestion DetectionLab »

Dashboard Splunk Classic (Simple XML), privé, construit à partir des recherches des investigations. Export complet : `sante_ingestion.xml`. Capture d'ensemble : `../preuves/06_dashboard.png`.

| # | Panneau | Visualisation | Ce qu'il montre |
|---|---|---|---|
| 1 | Événements par hôte et par heure (heure de l'événement) | aires empilées | volume par heure d'événement, première activité le 24/11 sur le DC |
| 2 | Événements par hôte et par heure (heure d'indexation) | colonnes empilées | le pic d'indexation du 03/12 à 14:00 |
| 3 | Doublons Sysmon par hôte | tableau | `total`, `uniques` et `dup_pct` par hôte |
| 4 | Événements indexés avant leur `_time` | tableau | 3 165 événements, tous sur WIN10 |
| 5 | Rafales d'indexation Sysmon, 03/12 14:30 à 15:00 | colonnes empilées | DC à 14:41-14:43, WIN10 à 14:44-14:45 |
| 6 | Latence d'indexation, 95e centile (latences inférieures à 1 h) | lignes | latence « normale » d'indexation par hôte |
| 7 | Sysmon : EventID par hôte (avant déduplication) | tableau | 13 identifiants, aucun ID 7 ni 10 |

## Lecture
- Les panneaux 1 et 2 ne montrent pas la même chose : l'un regroupe par heure de l'événement, l'autre par heure d'indexation. L'écart entre les deux est précisément ce que mesurent les investigations 03 et 04.
- Le taux du panneau 3 dépend de la date de mesure : l'excédent de copies est stable (DC 7 764, WIN10 5 431), mais le pourcentage baisse quand des événements uniques s'ajoutent.
- Le panneau 6 est volontairement limité aux latences inférieures à une heure. Sans cette limite, il est dominé par l'arriéré de la première ingestion (plus de 200 000 secondes) et ne dit rien de la latence courante. Il ne mesure donc pas les relectures.
- Le panneau 7 compte les événements avant déduplication.
