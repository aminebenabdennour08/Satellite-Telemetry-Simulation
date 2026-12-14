# 🛰️ Satellite Telemetry : Pico W → MQTT → Node-RED

Simulation d'un nanosatellite (type CubeSat) basée sur un **Raspberry Pi Pico W**. Le satellite collecte des données de plusieurs capteurs, calcule son attitude et son bilan énergétique, puis transmet une télémétrie complète en **MQTT** vers une **station sol Node-RED**, qui visualise et archive les mesures dans un fichier CSV.

Le projet est entièrement simulé sur [Wokwi](https://wokwi.com).

---

## 📐 Architecture

```
┌─────────────────────┐      Wi-Fi / MQTT       ┌────────────────────┐      ┌───────────────┐
│  Pico W (satellite) │ ──────────────────────► │  Broker EMQX       │ ───► │   Node-RED    │
│  Capteurs + calculs │   broker.emqx.io:1883   │  (broker public)   │      │ (station sol) │
└─────────────────────┘                         └────────────────────┘      └───────┬───────┘
                                                         │                           │
                                                         ▼                           ▼
                                               mosquitto_sub (debug)         Telemetry.csv
```

---

## 🔧 Matériel simulé

| Composant | Rôle | Connexion |
|---|---|---|
| Raspberry Pi Pico W | Microcontrôleur + Wi-Fi | n/a |
| BMP180 | Température et pression | I2C0 (GP0 SDA / GP1 SCL) |
| MPU6050 | IMU 6 axes (accéléromètre + gyroscope) | I2C0 (GP0 SDA / GP1 SCL) |
| DS1307 | Horloge temps réel (horodatage) | I2C1 (GP2 SDA / GP3 SCL) |
| Photorésistance (LDR) | Estimation de l'énergie solaire | ADC GP26 |
| Batterie | Mesure de la tension batterie | ADC GP27 |

> Deux bus I2C distincts sont utilisés : un pour les capteurs, un pour l'horloge RTC.

---

## ⚙️ Fonctionnalités

- **Acquisition multi-capteurs** : température, pression, luminosité, accélération, vitesse angulaire, heure.
- **Attitude** : calcul de roll, pitch et yaw à partir de l'IMU, lue à **10 Hz** (100 ms).
- **Calibration automatique du biais gyroscopique** au démarrage pour limiter la dérive.
- **Détection de manœuvre** : un flag est levé quand la norme de l'accélération dépasse **1,5 g**.
- **Modèle énergétique de la batterie** (2200 mAh, pack 2S de 6,0 V à 8,4 V) :
  - consommation de 150 mA en mode actif, 250 mA en manœuvre ;
  - recharge solaire proportionnelle à l'éclairement (500 mA max, rendement 85 %) ;
  - estimation du niveau de charge (%) et de la tension.
- **Communication Wi-Fi + MQTT** avec reconnexion automatique.
- **Télémétrie** : un paquet toutes les **15 secondes**.

---

## 📡 Protocole de télémétrie MQTT

Broker : `broker.emqx.io`, port `1883`, client ID `satellite-pico-w-amine`.

Chaque paquet est publié sur 16 topics :

| Topic | Description | Unité |
|---|---|---|
| `satellite/packet` | Numéro du paquet | n/a |
| `satellite/time` | Date et heure (RTC) | n/a |
| `satellite/temperature` | Température | °C |
| `satellite/pressure` | Pression | Pa / hPa selon la conversion du code |
| `satellite/solar` | Éclairement estimé | lux |
| `satellite/battery` | Niveau de batterie | % |
| `satellite/voltage` | Tension batterie estimée | V |
| `satellite/accel_x` `accel_y` `accel_z` | Accélération | g |
| `satellite/gyro_x` `gyro_y` `gyro_z` | Vitesse angulaire | °/s |
| `satellite/roll` `pitch` `yaw` | Attitude | ° |

Le topic `satellite/yaw` est publié **en dernier** : il marque la fin d'un paquet complet.

---

## 🧪 Vérifier la télémétrie avec Mosquitto

Nous avons utilisé **Mosquitto** (client `mosquitto_sub`) pour contrôler en ligne de commande que les données arrivent bien sur le broker, indépendamment de Node-RED.

Sous Windows (PowerShell), depuis le dossier d'installation de Mosquitto :

```powershell
.\mosquitto_sub -h broker.emqx.io -p 1883 -t "satellite/#" -v
```

- `-h` : adresse du broker
- `-p` : port MQTT
- `-t "satellite/#"` : souscription à tous les topics du satellite
- `-v` : affiche le nom du topic avec chaque message

Exemple de sortie :

```
satellite/packet 12
satellite/temperature 24.0
satellite/battery 85
...
satellite/yaw 3.2
```

---

## 🖥️ Station sol : Node-RED

Le flow Node-RED (`flows.json`) :

- souscrit aux topics `satellite/#` ;
- permet la visualisation des données en temps réel ;
- enregistre les mesures dans un fichier **`Telemetry.csv`** (nœud *file* en mode ajout) pour l'analyse post-mission.

> ⚠️ Le chemin du CSV est défini en dur dans le nœud « Enregistrer CSV » (`C:\Users\user\Desktop\ProjetIoT\Telemetry.csv`). Adaptez-le à votre machine après l'import.

### Import du flow

1. Ouvrir Node-RED (`http://localhost:1880`).
2. Menu ☰ → **Import** → sélectionner `flows.json`.
3. Vérifier le broker MQTT (`broker.emqx.io:1883`) et le chemin du fichier CSV.
4. Cliquer sur **Deploy**.

---

## 🚀 Lancer le projet

### 1. Simulation Wokwi

1. Créer un projet **Raspberry Pi Pico W** sur [wokwi.com](https://wokwi.com).
2. Copier les fichiers `sketch.ino`, `diagram.json` et `libraries.txt`.
3. Lancer la simulation (le Wi-Fi utilise le réseau `Wokwi-GUEST`).

### 2. Réception des données

- Soit avec **Mosquitto** (voir plus haut) pour un simple contrôle ;
- Soit avec **Node-RED** pour la visualisation et l'archivage.

---

## 📚 Bibliothèques utilisées

- `Adafruit BMP085 Library`
- `Adafruit MPU6050` et `Adafruit Sensor`
- `RTClib`
- `PubSubClient`
- `OneWire`, `DallasTemperature`, `DS18B20` (présentes dans `libraries.txt`)

---

## 📁 Structure du dépôt

```
.
├── sketch.ino          # Code du satellite (Pico W)
├── diagram.json        # Schéma de câblage Wokwi
├── libraries.txt       # Bibliothèques Wokwi
├── flows.json          # Flow Node-RED (station sol)
└── README.md
```

---
## 🛠️ Technologies

Raspberry Pi Pico W · C++ / Arduino · I2C · ADC · MQTT · EMQX · Mosquitto · Node-RED · Wokwi
