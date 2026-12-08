# 04. Cycle de vie du lab et anomalie d'horloge

## Démarrages et arrêts
```
index=win source="WinEventLog:System" (EventCode=6005 OR EventCode=6006 OR EventCode=1074)
earliest="12/02/2026:22:00:00"
| dedup _time host EventCode
| table _time host EventCode
| sort _time
```
Sysmon, quant à lui, journalise son démarrage (ID 4, `State=Started`) et ses erreurs internes (ID 255) :
```
index=win source="*Sysmon*"
| rex field=_raw "<EventID>(?<eid>\d+)</EventID>"
| search eid IN (4,16,255) | table _time host eid
```
| Session (UTC) | Démarrage dc / wef / win10 | Arrêt propre (6006) |
|---|---|---|
| 02/12 soir | 22:56 / 22:57 / 22:58 | 00:25 à 00:26 (le 03/12) |
| 03/12 matin | 11:56 / 11:58 / 11:58 | aucun |
| 03/12 après-midi | 14:40 / 14:42 / 14:43 | 14:57 à 14:59 |

- Démarrage toujours dans l'ordre DC, WEF, WIN10 (1 à 2 minutes d'écart).
- Les ID 255 (« media is write protected ») tombent 1 à 6 s après chaque 6006 : c'est un marqueur d'arrêt propre. La session du 03/12 matin s'est terminée sans 6006 ni ID 255.
- Les ID 16 (changement de configuration Sysmon) n'apparaissent qu'à l'installation (27/11) : la config n'a pas changé depuis.

## Événements indexés avant d'exister
```
index=win | where _time > _indextime + 300
| stats count min(_time) as t0 max(_time) as t1 min(_indextime) as i0 max(_indextime) as i1 by host source
| foreach t0 t1 i0 i1 [eval <<FIELD>>=strftime(<<FIELD>>,"%F %T")]
```
Observé : 3 165 événements, **tous sur WIN10** (Application 147, PowerShell 332, Security 2 304, System 382), tous indexés entre le 27/11 21:29:51 et 21:30:24, avec un `_time` du 28/11 00:02:49 au 28/11 05:25:34, soit 2 h 33 à 7 h 55 après l'indexation. Rien sur le DC, le WEF ni dans Sysmon.

## Ce qui sépare le texte d'en-tête et le `_time`
```
index=win host=WIN10 source="WinEventLog:Security" EventCode=4688 "Sysmon64.exe"
| rex "^(?<hdr>\d\d/\d\d/\d{4} \d\d:\d\d:\d\d [AP]M)"
| eval idx=strftime(_indextime,"%F %T") | table _time hdr idx | sort _time
```
Le lancement de Sysmon64 sert d'ancre (Sysmon donne 21:40:58 UTC). Observé : `_time` est correct (21:40:57), mais le texte d'en-tête de la première copie indique `01:40:57 PM` (8 h en arrière) alors que la seconde (indexée le 03/12) indique `09:40:57 PM`.

## Le journal System de WIN10 : changement de fuseau, mais pas (encore) de saut d'horloge
```
index=win host=WIN10 source="WinEventLog:System" ("Kernel-General" OR "Time-Service")
| dedup _time EventCode SourceName
| eval Message=substr(Message,1,200)
| table _time EventCode SourceName Message
| sort _time
```
Observé : 228 lignes (première page lue). Le 27/11 à **16:06:02**, le service de temps se synchronise avec `time.windows.com` (Time-Service 35) et Kernel-General 1 note un ajustement de quelques millisecondes. À **16:06:03**, Kernel-General 1 indique « System time adjusted to the new time zone » : **un changement de fuseau a bien eu lieu sur WIN10 ce jour-là**, et l'heure UTC avant et après est identique (pas de saut).
Ce n'est pas encore le saut de 8 h supposé : seule la première page des 228 lignes a été lue. Recherche qui isole tout changement d'heure d'au moins une minute :
```
index=win host=WIN10 source="WinEventLog:System" EventCode=1 SourceName="Microsoft-Windows-Kernel-General"
| rex "changed to (?<new>\S+Z) from (?<old>\S+Z)"
| eval d=round(strptime(substr(new,1,19),"%Y-%m-%dT%H:%M:%S")-strptime(substr(old,1,19),"%Y-%m-%dT%H:%M:%S"),0)
| where abs(d)>=60
| dedup _time new old
| table _time old new d
| sort _time
```
