# 02. Activité WinRM sur le DC (provisioning Vagrant)

**Question :** pourquoi le DC génère-t-il des centaines d'événements 4674 avec le compte `vagrant` et `wsmprovhost.exe` ?

## Étape 1 : isoler le motif (Event 4674, 02/12 22:57 à 23:01)
```
index=win host=DC EventCode=4674
earliest="12/02/2026:22:57:00" latest="12/02/2026:23:01:00"
| rex field=_raw "Account Name:\s+(?<subject_user>[^\r\n]+)"
| rex field=_raw "Process Name:\s+(?<process_name>[^\r\n]+)"
| rex field=_raw "Logon ID:\s+(?<logon_id>0x[0-9A-Fa-f]+)"
| rex field=_raw "Privileges:\s+(?<privilege>[^\r\n]+)"
| rex field=_raw "Object Type:\s+(?<object_type>[^\r\n]+)"
| stats count by subject_user process_name logon_id privilege object_type
| sort -count
```
Observé : 522 événements, motif dominant `WINDOMAIN\vagrant` / `wsmprovhost.exe` / `SeTakeOwnershipPrivilege`, sur de nombreux Logon ID distincts (des sessions séparées, à ne pas fusionner).
Un 4674 est une tentative d'opération sur un objet privilégié : **il n'établit pas qu'un changement de propriétaire ait réussi**.

## Étape 2 : le service WinRM
```
index=win host=DC earliest="12/02/2026:22:50:00" latest="12/02/2026:23:05:00"
("WinRM" OR "wsmprovhost.exe" OR "Remote Shell")
| table _time source sourcetype EventCode Message | sort _time
```
| Heure | Événement | Observation |
|---|---|---|
| 22:56:27 | 7036 | service WinRM démarré |
| 22:56:27 | 10121 | Basic sur HTTP non chiffré configuré (n'établit pas qu'il ait été utilisé) |
| 22:56:56 | 10120 | connexion HTTP non sécurisée depuis 192.168.121.1 |
| 22:56:58 | 4688 | `wsmprovhost.exe` créé |

## Étape 3 : identifier la source
`virsh domiflist` et `virsh net-dhcp-leases` : 192.168.121.1 est la passerelle de l'hôte (bridge `virbr4`, réseau `vagrant-libvirt`), DC en .170, WIN10 en .21, WEF en .168. La source n'est donc pas une adresse externe.

## Étape 4 : ascendance du processus (4688, Logon ID `0x4BA5D`)
`svchost.exe` → `winrshost.exe -Embedding` → `cmd.exe /C hostname` → `HOSTNAME.EXE`.
Piège : le PID `0xc88` apparaît d'abord comme `splunkd.exe`, puis comme `HOSTNAME.EXE` (**réutilisation de PID**, pas un lien entre les deux). Il faut lire horodatage et cycle de vie ensemble.

## Conclusion
| Question | Résultat |
|---|---|
| WinRM actif, connexion depuis l'hôte, compte `vagrant`, exécution distante de `hostname` | oui |
| Propriété modifiée avec succès | non établi |
| Basic effectivement utilisé | non établi |
| Processus de l'hôte à l'origine de chaque connexion | non identifié |
