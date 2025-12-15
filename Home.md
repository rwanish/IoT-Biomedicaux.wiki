# 🧠 Projet IoT – Monitoring Moteur & TinyML (Parkinson)

Bienvenue sur le **Wiki du projet IoT – Systèmes embarqués biomédicaux**.  
Ce Wiki accompagne le dépôt GitHub public et documente l’architecture, le code source, les modèles d’IA et les choix techniques du projet.

---

## Contexte du projet

Ce projet vise à démontrer la faisabilité technique d’un **système IoT embarqué multi-capteurs** destiné au **monitoring des troubles moteurs chez les patients atteints de la maladie de Parkinson**.

L’approche repose sur :
- l’analyse des **troubles moteurs** (marche, chutes, mouvements anormaux),
- le **monitoring physiologique** (fréquence cardiaque, SpO₂),
- l’utilisation de **modèles TinyML embarqués** pour une inférence locale (edge computing),
- une **architecture IoT complète** pour la centralisation et la visualisation des données.

Les troubles de la marche étant des biomarqueurs précoces du déclin cognitif, ce système s’inscrit dans une logique de **dépistage précoce et d’aide à la décision clinique**.

---

## Objectifs techniques

- Déployer **3 ESP32 spécialisés**, chacun associé à un capteur
- Implémenter des **modèles TinyML embarqués** (Edge Impulse)
- Assurer une **communication temps réel via MQTT**
- Centraliser et visualiser les données avec **Node-RED**
- Fournir un **code source clair, modulaire et réutilisable**

---

## Équipe projet

- Wiame Bourjila  
- Abdallah Hamrouni  
- Manar Krid  
- Dana Torrano  

---

## Architecture globale du système
[ Capteurs ] → [ ESP32 ] → MQTT → [ Mosquitto ] → [ Node-RED ]


- Chaque ESP32 publie ses données sur un **topic MQTT dédié**
- Node-RED centralise, visualise et déclenche les alertes
- Les modèles IA sont **exécutés localement** sur les ESP32 (TinyML)

---

## Dépôts GitHub – Code source

### 🔗 ESP32 – Capteurs

- ❤️ **Fréquence cardiaque & SpO₂ (MAX30102)**  
  https://github.com/manarkrid/Iot_FCSPO2

- 🧭 **Gyroscope – Analyse de la marche (MPU6050)**  
  https://github.com/abdallah-hamrouni/Gyloscope

- 🧍 **Accéléromètre – Détection de chute (MPU6050)**  
  https://github.com/wia-netizen/acc-l-rom-tre-

---

### 🧠 Modèles IA – TinyML

- 🤖 **Modèle TinyML – Accéléromètre**  
  https://github.com/abdallah-hamrouni/Mod-le_TinyML_acc-lerom-tre

- 🤖 **Modèle TinyML – Gyroscope**  
  https://github.com/abdallah-hamrouni/Mod-le_TinyML_Gyroscope

> Les modèles ont été entraînés avec **Edge Impulse**, puis exportés sous forme de **libraries Arduino** et intégrés aux projets ESP32 via PlatformIO.

---

## 📊 Flow Node-RED

Le Flow Node-RED assure :
- l’abonnement aux **topics MQTT** publiés par les trois ESP32,
- la **visualisation en temps réel** de la fréquence cardiaque (FC), de la SpO₂ et des états de mouvement,
- la **gestion des alertes** lors d’événements critiques (chute détectée, anomalie physiologique).

📁 Le flow Node-RED est fourni dans un **dossier dédié** du dépôt GitHub [`node-red/node-red-flows-parkinson.json`](https://github.com/rwanish/IoT-Biomedicaux/blob/main/node-red/node-red-flows-parkinson.json) et peut être **importé directement** dans Node-RED.


---

## 🧭 Navigation du Wiki

- ▶️ [TP1 – Setup ESP32 & Raspberry Pi](TP1)  
  Installation, prérequis et environnement de travail

- ▶️ [TP2 – Communication MQTT & Node-RED](TP2)  
  Topics MQTT, formats de messages, dashboards

- ▶️ [TP3 – Parallélisation de tâches avec FreeRTOS, communication I2C entre deux ESP32 et tests de capteurs pour le projet](TP3 TP4)  
  Multitâche, communication inter-capteurs et validation (pas fait : réflexion sur l'idée)

- ▶️ [Photos & Démonstration](Photos)  
  Prototypes et tests

---