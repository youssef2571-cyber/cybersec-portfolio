# Preuves à joindre avant de publier

Règle : pas de preuve, pas d'affirmation. Une capture dont le chiffre diffère du texte corrige le texte, pas l'inverse.

| Fichier | Contenu | Statut |
|---|---|---|
| `01_sysmon_rex.png` | EventID Sysmon par hôte (39 lignes) | prête |
| `01_sysmon_ids_tous_hotes.png` | 13 identifiants au total, aucun 7 ni 10 | prête (ex-`Screenshot_..._230721`) |
| `02_chaine_processus.png` | chaîne `svchost` → `winrshost` → `cmd` → `hostname` | **à refaire** : la capture actuelle ne montre que la première ligne (le `splunkd` en `0xc88`) |
| `03_doublons_par_hote.png` | doublons bornés au 03/12 14:49 | prête |
| `03_doublons_au_07-12.png` | mêmes doublons au 07/12 | prête (ex-`Screenshot_..._232446`) |
| `03_histogramme_indexation.png` | 14 740 événements à 14:00 | prête |
| `03_rafales_par_minute.png` | DC 14:41-14:43, WIN10 14:44-14:45 | prête |
| `03_relecture_toutes_sources.png` | événements de plus d'un jour indexés le 03/12 entre 14:30 et 15:00, toutes sources | **à refaire** : « All time » |
| `04_temps_apres_indexation.png` | 3 165 événements WIN10 | prête |
| `04_sessions.png` | 6005, 6006, 1074 | **à refaire** : 42 lignes, passer à « 50 per page » |
| `04_horloge_system_log.png` | Kernel-General et Time-Service sur WIN10 | prête (ex-`Screenshot_..._233544`), résultat de la recherche `d` à ajouter |
| `06_dashboard.png` | dashboard complet, tous les panneaux visibles | |
| `../splunk/sante_ingestion.xml` | export du dashboard (Edit → Source) |
