# TP1 – Mise en route ESP32 & Raspberry Pi

## Objectifs
- Programmer les ESP32 avec VSCode/PlatformIO
- Relever leurs adresses MAC
- Installer Linux sur le Raspberry Pi
- Relever l’adresse MAC & IP du Raspberry Pi
- Tester un montage simple (LED, bouton)

## Adresses MAC des ESP32
| Membre   | Adresse MAC              |
|----------|--------------------------|
| Manar    | 24:DC:C3:14:41:30        |
| Dana     | 24:DC:C3:14:33:6C        |
| Wiame    | EC:62:60:11:91:B8        |
| Abdallah | 24:DC:C3:14:36:AC        |

## Raspberry Pi
- **Adresse MAC** : 88:A2:9E:3D:8D:DE  
- **Adresse IP**  : 172.18.32.72  
- **Login** : `iot` / `iotisis`  
- **WiFi SSID** : `iot` / **MDP** : `iotisis`

## Étapes
1)
- Brancher clavier + câbles blancs
- `ip a` pour récupérer l’IP
- Test connexion réseau
2)
- Taper commande "ip a"
![image6](https://github.com/user-attachments/assets/74c81b2f-200e-494d-abd3-d2f88696624c)
📌 NE PAS OUBLIER
→ Build - Upload - PlatformIO : Serial Monitor
3) LED
- 220 ohms
- Utiliser notation: ex: IO105


## 📸 Résultats
- Image de LED en marche : 
![image9](https://github.com/user-attachments/assets/7f2ace8b-0a8f-455d-b369-0219e74fe19c)
![image8](https://github.com/user-attachments/assets/f31ab9ab-b913-4466-85eb-2a9ae5bbed69)
![image5](https://github.com/user-attachments/assets/1d9021a5-9332-40c6-add5-cddf7cd3aa66)

## 🔗 Ressources
- [ESP32 MAC Address](https://deepbluembedded.com/esp32-mac-address-get-change-arduino/)  
- [ESP32 Pinout Reference](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/)
