# 📡 Vela Track Gateway

Shore-based receiver station firmware for the **[Vela Track](https://github.com/vela-track)** ecosystem. Built on the **ESP32-S3**, it bridges the offshore LoRa radio network to the cloud MQTT broker by receiving packets from up to 100 sailboats and publishing them over TLS (**MQTTS**).

---

## 🛠️ Required Hardware

* **Microcontroller:** ESP32-S3 (DevKitC-1 with hardware-accelerated TLS cryptography)
* **LoRa Transceiver:** SX1276 / SX1262 (915 MHz) with high-gain external antenna
* **Connectivity:** 2.4 GHz Wi-Fi (4G/5G cellular router or yacht club base network)

### Default Pinout (ESP32-S3)

| Peripheral | Module Pin | ESP32-S3 Pin | Protocol |
| :--- | :--- | :--- | :--- |
| **LoRa** | SCK / MISO / MOSI | GPIO 12 / GPIO 13 / GPIO 11 | SPI |
| **LoRa** | NSS (CS) / RST / DIO0 | GPIO 10 / GPIO 9 / GPIO 8 | GPIO |

---

## 🔄 MQTT Topic Routing

Each incoming LoRa packet has its `id` field parsed and is published to the **EMQX Cloud Serverless** broker (port `8883` with TLS) using the following topic hierarchy:

* **Topic Pattern:** `sensores/{boat_id}` (e.g., `sensores/V01`, `sensores/V42`)
* **QoS:** `0` (*At Most Once* — optimized for continuous 1 Hz live telemetry)
* **Payload:** 64 bytes (raw tracker JSON payload)

---

## 🚀 Building and Configuration

1. Clone the repository:
   ```bash
   git clone https://github.com/gateway.git
   cd gateway
   ```
2. Copy the example credentials header and fill in your Wi-Fi and MQTT broker details:
   ```bash
   cp include/secrets.example.h include/secrets.h
   ```
   ```cpp
   #define WIFI_SSID "Regatta_Base_WiFi"
   #define WIFI_PASS "WiFiPassword"

   #define MQTT_HOST "://emqxsl.com"
   #define MQTT_PORT 8883
   #define MQTT_USER "sensor_user"
   #define MQTT_PASS "StrongDevicePassword"
   ```
3. Ensure the root CA certificate (`emqxsl-ca.crt`) is included in the `data/` folder or embedded in the firmware.
4. Compile and flash to the ESP32-S3:
   ```bash
   pio run --target upload
```
