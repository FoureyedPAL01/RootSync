<div align="center">

<br />

<img src="https://img.shields.io/badge/version-1.0-0A84FF?style=for-the-badge&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/platform-Android%20%7C%20ESP32-0A84FF?style=for-the-badge&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/license-MIT-FFD60A?style=for-the-badge&labelColor=0D0D0D" />
<img src="https://img.shields.io/badge/status-In%20Progress-FF9F0A?style=for-the-badge&labelColor=0D0D0D" />

<br /><br />

<pre align="center">
██████╗  ██████╗  ██████╗ ████████╗███████╗██╗   ██╗███╗   ██╗ ██████╗
██╔══██╗██╔═══██╗██╔═══██╗╚══██╔══╝██╔════╝╚██╗ ██╔╝████╗  ██║██╔════╝
██████╔╝██║   ██║██║   ██║   ██║   ███████╗ ╚████╔╝ ██╔██╗ ██║██║
██╔══██╗██║   ██║██║   ██║   ██║   ╚════██║  ╚██╔╝  ██║╚██╗██║██║
██║  ██║╚██████╔╝╚██████╔╝   ██║   ███████║   ██║   ██║ ╚████║╚██████╗
╚═╝  ╚═╝ ╚═════╝  ╚═════╝    ╚═╝   ╚══════╝   ╚═╝   ╚═╝  ╚═══╝ ╚═════╝
</pre>

### **IoT Smart Irrigation System**

*Sense the soil. Check the sky. Water only when it matters.*

<br />

</div>

---

## Table of Contents

- [Overview](#-overview)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Hardware](#-hardware)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Project Status](#-project-status)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌱 Overview

**RootSync** connects an ESP32 in the soil to a native Android app through Supabase. The controller measures conditions and runs the pump, while the app lets you follow your plants from your phone.

> **Core idea:** Water only when the soil is dry and rain is unlikely.

---

## 🧩 Architecture

```
┌───────────────────┐        ┌───────────────────┐        ┌───────────────────┐
│   ESP32 firmware  │  REST  │      Supabase     │  sync  │    Android app    │
│   Sensors + pump  │───────►│  Postgres / Auth  │◄──────►│  Kotlin / Compose │
└───────────────────┘        │      Realtime     │        └───────────────────┘
                             └───────────────────┘
          ▲                                                         │
          └────── HiveMQ MQTT (manual control, in progress) ────────┘
```

The ESP32 and the app also fetch weather data from Open-Meteo.

### `esp32`: Field Controller

| Feature | Description |
|---|---|
| 📡 **Sensing** | Soil moisture, temperature, humidity, rain and flow every 5 s |
| 💧 **Auto irrigation** | Waters when soil is dry and no rain is expected |
| ⏱️ **Safety cut-off** | Manual pump runs stop after 2 minutes |
| 🗂️ **Logging** | Sends readings and pump runs to Supabase |

### `app`: Android Client

| Feature | Description |
|---|---|
| 📊 **Dashboard** | Sensor gauges and pump control |
| 🌿 **Crop Profiles** | Plant care data from Perenual |
| 📈 **Trends** | Soil moisture and water usage charts |
| 🌦️ **Weather** | Forecast and air quality |
| 🔔 **Alerts** | Alert history and push notifications |
| 🧪 **Fertigation** | Fertilizer application history |
| 👤 **Accounts** | Email and username sign in, device linking by UUID |

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| App | Kotlin, Jetpack Compose, Material 3, Hilt, Navigation Compose |
| Data | Supabase (PostgreSQL, Auth, Realtime, Edge Functions), Retrofit, DataStore |
| Messaging | HiveMQ Cloud, Eclipse Paho, Firebase Cloud Messaging |
| UI extras | Vico charts, Lottie animations, Coil |
| Hardware | ESP32 (Arduino framework) |

---

## 🔌 Hardware

| Component | ESP32 pin |
|---|---|
| Soil moisture sensor (analog) | GPIO 34 |
| DHT11 temperature and humidity | GPIO 4 |
| Rain sensor (digital) | GPIO 35 |
| YF-S201 flow sensor | GPIO 18 |
| Pump relay | GPIO 26 |

---

## 🚀 Getting Started

### Prerequisites
- Android Studio with JDK 17 or newer, Android SDK 36, a device or emulator on Android 8.0 (API 26) or newer
- Supabase, Firebase and HiveMQ Cloud accounts
- Arduino IDE with ESP32 board support

### Installation

**Step 1: Clone**
```bash
git clone https://github.com/FoureyedPAL01/RootSync.git
```

**Step 2: Set up Supabase**
The database migrations and Edge Function sources are not in this repository, so the backend has to be recreated by hand.

- **Tables:** `users`, `devices`, `sensor_readings`, `crop_profiles`, `pump_logs`, `alerts`, `fertigation_logs`, `device_commands`, `device_tokens`
- **Edge Functions called by the app:** `perenual-lookup`, `delete-account`
- Enable Row Level Security, and Realtime on the tables the app streams

The models in `app/src/main/java/com/project/rootsync/data/model/` show the expected columns.

**Step 3: Run the Android app**
Create `local.properties` in the project root (Android Studio may have created it already):

```properties
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
HIVEMQ_HOST=your-cluster.hivemq.cloud
HIVEMQ_USERNAME=your-username
HIVEMQ_PASSWORD=your-password
```

Add your Firebase `google-services.json` to `app/`, then run:

```bash
./gradlew installDebug
```

If the build fails with `Cannot add extension with name 'kotlin'`, it is likely the Android Gradle Plugin 9 built-in Kotlin support clashing with the Kotlin Android plugin.

**Step 4: Flash the ESP32**
1. Install the `PubSubClient`, `ArduinoJson` (v7) and `DHT sensor library` libraries.
2. Copy `esp32/config.h.example` to `esp32/config.h` and fill in Wi-Fi, Supabase, MQTT, device UUID and location.
3. Upload `esp32/esp32.ino`.

`config.h`, `local.properties` and `google-services.json` hold secrets and are gitignored.

---

## 📁 Project Structure

```
app/        Android app (com.project.rootsync)
  data/       models, repositories, weather API
  di/         Hilt modules
  domain/     irrigation calculations
  service/    MQTT and notifications
  ui/         screens, components, navigation, theme
  viewmodel/  screen state
esp32/      firmware
supabase/   local CLI configuration
```

(The `app/` subfolders live under `app/src/main/java/com/project/rootsync/`.)

---

## 🚧 Project Status

This is a student project and some parts are incomplete:

- **Device selection:** several screens still use a placeholder device ID.
- **Manual pump control:** the app never connects to the MQTT broker, and its topic and message format differ from the firmware's (`rootsync/<id>/pump` with plain text, against `devices/<id>/control` with JSON).
- **Weather screen:** location is fixed at 0, 0.
- **Firmware compile:** `supabase_client.h` uses `DEFAULT_IRRIGATE_SEC` and `DEFAULT_RAIN_SKIP`, while `config.h.example` defines `DEFAULT_IRRIGATE_SECS` and `DEFAULT_RAIN_SKIP_PCT`.
- **Security:** the firmware skips TLS certificate verification.
- **Water usage:** the firmware estimates it from run time (0.5 L/min), not from the flow sensor.

---

## 🤝 Contributing

1. **Fork** this repository
2. **Create** a branch: `git checkout -b feature/your-feature`
3. **Commit** your changes
4. **Push** the branch and **open** a Pull Request against `main`

---

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">

<br />

**Built to keep roots and data in sync.** 🌱

<br />

<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
<img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white" />

</div>
