# Investigations Splunk — DetectionLab (Santé de l'ingestion)

Ce dossier regroupe les preuves d'investigation Splunk sur l'environnement DetectionLab ainsi que l'export XML du tableau de bord (`../splunk/sante_ingestion.xml`).

## Captures d'écran et preuves

### 1. Télémétrie Sysmon & Chaîne de processus

* **EventID Sysmon par hôte (39 lignes)** :
  ![EventID Sysmon par hôte](./01_sysmon_rex.png)

* **13 identifiants au total, aucun 7 ni 10** :
  ![13 identifiants Sysmon tous hôtes](./01_sysmon_ids_tous_hotes.png)

* **Chaîne de processus (`svchost` → `winrshost` → `cmd` → `hostname`)** :
  ![Chaîne de processus](./02_chaine_processus.png)

### 2. Indexation, doublons et rafales

* **Doublons bornés au 03/12 14:49** :
  ![Doublons par hôte](./03_doublons_par_hote.png)

* **Mêmes doublons au 07/12** :
  ![Doublons au 07-12](./03_doublons_au_07-12.png)

* **Histogramme d'indexation (14 740 événements à 14:00)** :
  ![Histogramme d'indexation](./03_histogramme_indexation.png)

* **Rafales par minute (DC 14:41–14:43, WIN10 14:44–14:45)** :
  ![Rafales par minute](./03_rafales_par_minute.png)

> **Note :** `03_relecture_toutes_sources.png` (*événements de plus d'un jour indexés le 03/12 entre 14:30 et 15:00, toutes sources — « All time »*) n'est pas encore présent dans le dépôt.

### 3. Horloge, sessions et tableau de bord

* **Horloge système (`Kernel-General` et `Time-Service` sur WIN10)** :
  ![Horloge system log](./04_horloge_system_log.png)

* **3 165 événements WIN10 après indexation** :
  ![Temps après indexation](./04_temps_apres_indexation.png)

* **Dashboard complet (tous les panneaux visibles)** :
  ![Dashboard santé ingestion](./06_dashboard.png)

> **Notes :**
> * `04_sessions.png` (*6005, 6006, 1074 — 42 lignes, passer à « 50 per page »*) n'est pas encore présent dans le dépôt.
> * Export XML du dashboard : [`../splunk/sante_ingestion.xml`](../splunk/sante_ingestion.xml) (également copié localement sous [`./sante_ingestion.xml`](./sante_ingestion.xml)).

---

## Suivi des fichiers et statuts

| Fichier | Contenu | Statut |
| :--- | :--- | :--- |
| `01_sysmon_rex.png` | EventID Sysmon par hôte (39 lignes) | Prête |
| `01_sysmon_ids_tous_hotes.png` | 13 identifiants au total, aucun 7 ni 10 | Prête |
| `02_chaine_processus.png` | Chaîne `svchost` → `winrshost` → `cmd` → `hostname` | Présente (à vérifier) |
| `03_doublons_par_hote.png` | Doublons bornés au 03/12 14:49 | Prête |
| `03_doublons_au_07-12.png` | Mêmes doublons au 07/12 | Prête |
| `03_histogramme_indexation.png` | 14 740 événements à 14:00 | Prête |
| `03_rafales_par_minute.png` | DC 14:41–14:43, WIN10 14:44–14:45 | Prête |
| `03_relecture_toutes_sources.png` | Événements de plus d'un jour indexés le 03/12 entre 14:30 et 15:00, toutes sources (`All time`) | Manquante |
| `04_temps_apres_indexation.png` | 3 165 événements WIN10 | Prête |
| `04_sessions.png` | 6005, 6006, 1074 (42 lignes, passer à « 50 per page ») | Manquante |
| `04_horloge_system_log.png` | `Kernel-General` et `Time-Service` sur WIN10 | Prête |
| `06_dashboard.png` | Dashboard complet, tous les panneaux visibles | Présente (à vérifier) |
| `../splunk/sante_ingestion.xml` | Export du dashboard (`Edit → Source`) | Présente |
