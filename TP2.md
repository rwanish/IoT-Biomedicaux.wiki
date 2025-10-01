# TP2 – Communication MQTT avec Node-RED

## Objectifs
- Uploader `esp32GetIpAddress` sur chaque ESP32
- Relever et documenter les adresses IP
- Réaliser les 3 circuits du Wiki Circuits-Documentation
- Installer Node-RED et Mosquitto sur le Raspberry Pi
- Tester la communication MQTT entre ESP32 et Raspberry

## Adresses ESP32 & IP
| ESP32 (MAC)         | IP            |
|----------------------|---------------|
| 24:DC:C3:14:41:30    | 172.18.32.117 |
| 24:DC:C3:14:33:6C    | 172.18.32.118 |
| 24:DC:C3:14:36:AC    | 172.18.32.120 |

## Etapes
→ const char *mqtt_server = "172.18.32.72"
→ Node RED :
- Télécharger la palette → installer dans la palette "Fuse"
- Importer / Sélectionner / Téléchargement
- Noeud MQTT --- 

## Raspberry Pi
- Récupérer IP via `ip a`  
- Activer SSH : `service ssh start`  
- Connexion depuis PC :  
  ```bash
  ping 172.18.xx.xx
  ssh iot@172.18.xx.xx

<img width="416" height="423" alt="image" src="https://github.com/user-attachments/assets/4d9f9e84-254b-473f-af41-c94300f64754" />
