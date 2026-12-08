# 03. Qualité d'ingestion : doublons

**Question :** les volumes Sysmon sont-ils fiables ?

## Mesurer les doublons
```
index=win source="*Sysmon*" earliest=0 latest="12/03/2026:14:49:00"
| rex field=_raw "<EventRecordID>(?<rid>\d+)</EventRecordID>"
| eval k=host."-".rid
| stats count as total dc(k) as uniques by host
```
Mesure bornée au 03/12 à 14:49 (preuve : `03_doublons_par_hote.png`) :

| Hôte | Événements | Uniques | Excédent |
|---|---|---|---|
| DC | 18 110 | 10 346 | 7 764 (42,9 %) |
| WIN10 | 11 193 | 5 762 | 5 431 (48,5 %) |
| WEF | 3 335 | 3 335 | 0 |

Observé : le WEF est propre ; DC et WIN10 sont gonflés. Tous les comptes par hôte sont donc à corriger avant d'en tirer un seuil ou un baseline.

### Quatre jours plus tard (07/12, sans borne de temps)
Même recherche sans `latest`, avec `| eval dup_pct=round((total-uniques)*100/total,1)` :

| Hôte | Événements | Uniques | Excédent | Taux |
|---|---|---|---|---|
| DC | 23 258 | 15 494 | 7 764 | 33,4 % |
| WIN10 | 15 895 | 10 464 | 5 431 | 34,2 % |
| WEF | 7 694 | 7 694 | 0 | 0,0 % |

**Établi :** l'excédent est resté exactement le même (7 764 et 5 431). Aucune nouvelle copie en quatre jours : le taux baisse parce que des événements uniques s'ajoutent, pas parce que les doublons disparaissent. Le pourcentage dépend donc de la date de mesure ; l'excédent absolu, lui, est stable.

## Quand les copies ont-elles été indexées ?
```
index=win source="*Sysmon*"
| eval h=strftime(_indextime,"%Y-%m-%d %H:00")
| stats count by h
| sort h
```
Observé : environ 500 événements par heure en régime normal, **14 740 dans l'heure de 14:00 le 03/12** (preuve : `03_histogramme_indexation.png`).
Détail par minute (même heure, DC et WIN10) :
```
index=win source="*Sysmon*" host IN (DC,WIN10)
| where _indextime>=strptime("2026-12-03 14:00","%Y-%m-%d %H:%M") AND _indextime<strptime("2026-12-03 15:00","%Y-%m-%d %H:%M")
| eval m=strftime(_indextime,"%H:%M")
| stats count by host m
| sort m
```
Observé : DC 392 + 4 243 + 3 442 = 8 077 événements entre 14:41 et 14:43, WIN10 4 845 + 860 = 5 705 entre 14:44 et 14:45, soit à peine plus que les excédents mesurés (7 764 et 5 431) ; la différence correspond à des événements de démarrage normaux. Chaque rafale commence dans la minute qui suit le démarrage de l'hôte (14:40:52 et 14:43:19 d'après le System log).
**Établi :** une relecture unique de l'historique, juste après le démarrage. **Cause non vérifiée** (les logs `_internal` du DC pour cette heure ne montrent que des avertissements de configuration).

## La relecture ne se limite pas à Sysmon
```
index=win _index_earliest="12/03/2026:14:30:00" _index_latest="12/03/2026:15:00:00" earliest=0
| where (_indextime - _time) > 86400
| stats count by host
| where count > 500
```
Observé (toutes sources, événements de plus d'un jour indexés dans la demi-heure) : DC 45 864, WEF 63 066, WIN10 13 595 (capture `03_relecture_toutes_sources.png`, **à relancer avec « All time »** : le sélecteur affichait « Last 1 week »). Le WEF est donc concerné, alors que ses événements Sysmon n'avaient aucune copie : la relecture a touché d'autres sources que Sysmon sur les trois hôtes. Une partie de ces événements peut être l'ingestion tardive d'un arriéré plutôt que des copies : seule une mesure par source l'établirait.

## Un chemin d'ingestion de plus sur le DC (Security)
```
index=win source="WinEventLog:Security"
| stats count as n earliest(_time) as t0 latest(_time) as t1 by host sourcetype
| eval t0=strftime(t0,"%F %T"), t1=strftime(t1,"%F %T")
```
Observé : sur le DC, `wineventlog` (minuscule) couvre du 24/11 au 27/11 13:52, et `WinEventLog` prend le relais à partir de 13:37. Deux configurations successives. WEF et WIN10 n'ont que `WinEventLog`.

## Noms d'hôte multiples
```
index=win source="WinEventLog:Security" | rex "ComputerName=(?<cn>\S+)" | stats count by host cn | sort host -count
```
Observé : le DC apparaît sous `dc.windomain.local`, `dc` et `vagrant-2016` ; WIN10 sous `win10.windomain.local`, `win10`, `vagrant-10` et `VAGRANT-4C9300L`. Les noms `vagrant-*` datent de la construction des images (origine : hypothèse). Le `host` Splunk reste la bonne clé d'identité.
