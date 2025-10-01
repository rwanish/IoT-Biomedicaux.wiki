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

##  Étapes ESP32
→ Définir dans le code :  
```cpp
const char *mqtt_server = "172.18.32.72";
→ Node RED :
- Télécharger la palette → installer dans la palette "Fuse"
- Importer / Sélectionner / Téléchargement
- Noeud MQTT --- 
```

## Raspberry Pi – Configuration complète
1. Connexion initiale & récupération de l’IP
- Démarrage du Raspberry Pi avec écran et clavier connectés
- Connexion au réseau WiFi de l'école
- Ouverture du terminal et exécution : ip a

3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    inet 172.18.32.72/24 brd 172.18.32.255

Adresse IP Raspberry Pi : 172.18.32.72

2. Activation du service SSH
sudo service ssh start
sudo systemctl status ssh

Résultat : Service actif (active running)

3. Connexion SSH depuis le PC de TP

- Test de connectivité (ping) :
ping 172.18.32.72

- Connexion SSH :
ssh iot@172.18.32.72

- Authentification :
Username : iot
Password : Iot2025*

Résultat : Connexion établie avec succès

4. Installation & configuration de Node-RED
- Guide suivi : Getting Started with Node-RED on Raspberry Pi
- Étapes réalisées :
   Installation réussie
   Service configuré en démarrage automatique
   Authentification activée (admin / mot de passe défini)
   Palette "Fuse" installée
Accès à l’interface : http://172.18.32.72:1880/

Résultat : Interface Node-RED opérationnelle

5. Installation & configuration de Mosquitto (MQTT Broker)
- Guide suivi : How to Install Mosquitto Broker on Raspberry Pi
- Installation réussie
- Configuration appliquée :
  Port : 1883
  Mode : Accès distant sans authentification (selon consignes TP)

6. Tests de visualisation & contrôle via Node-RED
- Accès dashboard : http://172.18.32.72:1880/ui
- Éléments visualisés :
  Graphiques en temps réel des capteurs
  Boutons de contrôle des actionneurs
  Indicateurs d’état des ESP32

- Tests :
  Envoi de commandes depuis Node-RED → ESP32
  Réception et exécution par les ESP32
  Retour d’état en temps réel sur le dashboard

## Schéma de communication
```
[ ESP32 capteur/actionneur ] 
          ⇅ (MQTT)
       [ Mosquitto Broker ]
          ⇅ (flux MQTT)
          [ Node-RED ]
          ⇅ (interface web)
   [ Dashboard - http://172.18.32.72:1880/ui ]
```

## Conclusion TP2
- Configuration complète du Raspberry Pi en mode headless
- Installation & configuration du broker MQTT (Mosquitto)
- Mise en place de Node-RED avec authentification + palette Fuse
- Programmation & déploiement de 3 ESP32 distincts
- Communication MQTT bidirectionnelle ESP32 ↔ Raspberry Pi
- Visualisation & contrôle via le dashboard Node-RED

## Identifiants Raspberry Pi
- User : iot
- Password : Iot2025*
- Passphrase : IOT2025*

<img width="416" height="423" alt="image" src="https://github.com/user-attachments/assets/4d9f9e84-254b-473f-af41-c94300f64754" /> ```