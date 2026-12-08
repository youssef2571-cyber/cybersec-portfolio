# 01. Inventaire de la télémétrie et extraction Sysmon

**Question :** quelles sources arrivent dans Splunk, et peut-on exploiter Sysmon ?

## Inventaire
```
index=win | stats count by host sourcetype source | sort host
```
Observé : les trois machines (DC, WEF, WIN10) alimentent l'index `win` avec Security, System, Application, PowerShell et Sysmon. Le casing du sourcetype n'est pas uniforme (`WinEventLog` et `wineventlog`) : voir l'investigation 03.

## Le champ `EventCode` de Sysmon est vide
Recherche : `stats count by host EventCode` sur `XmlWinEventLog:Microsoft-Windows-Sysmon/Operational`.
Résultat : des milliers d'événements, mais aucune ligne en statistiques. Les événements existent ; Splunk n'extrait pas l'identifiant. Le XML brut contient bien `<EventID>1</EventID>`.
Cause : **non vérifiée** (probablement un add-on Windows/Sysmon absent ou inactif sur le search head).

## Contournement avec `rex`
```
index=win source="*Sysmon*"
| rex field=_raw "<EventID>(?<sysmon_eid>\d+)</EventID>"
| stats count by host sysmon_eid
| sort host sysmon_eid
```
Observé : 39 lignes (3 hôtes × 13 identifiants distincts), avant déduplication.

Pour voir tous les hôtes d'un coup :
```
index=win sourcetype="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
| rex "<EventID>(?<EventCode>\d+)</EventID>"
| stats count by EventCode
| sort - count
```
Observé : 13 identifiants au total : 1 (29 905), 22 (7 189), 13 (5 227), 11 (3 128), 3 (288), 12 (217), 8 (110), 2 (29), 255 (28), 4 (26), 6 (22), 5 (13), 16 (4). Total 46 186 événements, doublons inclus.

**Les ID 7 (image load) et 10 (process access) n'apparaissent sur aucun hôte** [établi] : si la configuration Sysmon ne les journalise pas, aucune détection d'accès à LSASS n'est possible côté Sysmon. Config active : à vérifier.

## Leçons
- Valider un champ avant de construire une règle dessus.
- `stats` est sensible à la casse : `System32` et `system32` apparaissent comme deux valeurs.
- `svchost.exe` porte l'essentiel du DNS Windows : l'image seule n'attribue rien à une application, il faut lire `QueryName`.
