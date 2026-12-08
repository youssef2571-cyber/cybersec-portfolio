# Lab SOC : DetectionLab + Splunk

Investigations de télémétrie Windows (Sysmon, Security, PowerShell, System) dans un lab personnel, avec Splunk Enterprise comme outil d'analyse.
Chaque affirmation de ce dépôt est rattachée à une recherche SPL reproductible. Les faits établis, les hypothèses et les points non vérifiés sont séparés explicitement.

## Le lab
| Machine | Rôle |
|---|---|
| Parrot OS | Hôte, hyperviseur (libvirt / Vagrant) |
| DC | Windows Server 2022 : Active Directory, DNS |
| WEF | Windows Server 2022 : Windows Event Forwarding |
| WIN10 | Poste Windows 10 joint au domaine |
| Logger | Ubuntu 20.04 : Splunk Enterprise (interface 10.6.2.5), index `win` |

Sources : Security, System, Application, PowerShell/Operational, Sysmon (15.22). Collecte par Splunk Universal Forwarder (8.2.2.1, version lue dans les métadonnées des binaires Sysmon).
Aucun composant d'IA dans ce lab : c'est une base d'observation, pas un détecteur.

## Compétences Splunk démontrées
| Compétence | Où le voir |
|---|---|
| SPL : `stats`, `eval`, `where`, `rex`, `foreach`, `strftime` / `strptime`, `dc()` | toutes les investigations |
| Extraction de champs depuis du XML et du texte brut avec `rex` quand l'extraction automatique échoue | [01](investigations/01-telemetrie-et-sysmon.md) |
| Corrélation d'événements Windows (Logon ID, ascendance de processus, réutilisation de PID) | [02](investigations/02-winrm-vagrant.md) |
| Qualité d'ingestion : doublons, `_time` contre `_indextime`, histogrammes d'indexation, sourcetypes | [03](investigations/03-qualite-ingestion.md) |
| Reconstitution du cycle de vie des machines (démarrages, arrêts, horloge) | [04](investigations/04-cycle-de-vie-et-horloge.md) |
| Dashboard Classic (Simple XML) : tableaux et graphiques de santé d'ingestion | [splunk/dashboard.md](splunk/dashboard.md) |

## Résultats principaux
| Constat | Preuve |
|---|---|
| Sysmon : 43 % (DC) et 48,5 % (WIN10) des événements étaient des doublons au 03/12 à 14:49, WEF 0 %. Au 07/12, 33,4 % et 34,2 % : les événements uniques s'accumulent alors que le nombre de copies (7 764 et 5 431) n'a pas bougé | investigation 03 |
| Ces doublons viennent d'une seule relecture, datée à la minute : DC 14:41 à 14:43, WIN10 14:44 à 14:45 le 03/12, juste après leur démarrage | investigation 03 |
| La relecture du 03/12 ne touche pas que Sysmon : toutes sources confondues, des dizaines de milliers d'événements de plus d'un jour ont été indexés sur les trois hôtes entre 14:30 et 15:00 | investigation 03 |
| 3 165 événements WIN10, tous indexés dans un lot de 33 secondes, ont un `_time` postérieur à leur indexation (jusqu'à 7 h 55) | investigation 04 |
| Activité WinRM sur le DC : chaîne `svchost` → `winrshost` → `cmd` → `hostname`, compte `vagrant`, source = passerelle de l'hôte | investigation 02 |

## Dashboard
Dashboard Splunk Classic « Santé d'ingestion DetectionLab » : il met en images les anomalies trouvées dans les investigations (événements par heure d'événement et par heure d'indexation, doublons Sysmon par hôte, rafales d'indexation, événements indexés avant leur `_time`, latence d'indexation, répartition des EventID Sysmon).

![Dashboard Santé d'ingestion](preuves/06_dashboard.png)

- Panneaux et lecture : [splunk/dashboard.md](splunk/dashboard.md)
- Export du dashboard : [preuves/sante_ingestion.xml](preuves/sante_ingestion.xml)

## Ce que ce projet ne couvre pas
Pas d'alertes ni de règles de détection dans ce dépôt : le travail est de l'investigation et de la visualisation d'ingestion. Pas d'administration Splunk (configuration des inputs, add-ons, index) : le lab a été déployé avec DetectionLab. L'origine exacte de plusieurs phénomènes reste à vérifier, et c'est indiqué à chaque fois.

## Reproduire
Les recherches sont dans chaque investigation, avec le résultat observé. Les captures d'écran vont dans `preuves/` (voir `preuves/README.md`).
