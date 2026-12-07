# Esp32Construction — ESP-IDF C Device SDK for SAIOT (UFRN)

Modular **ESP32 (ESP-IDF)** C component library developed for the **SAIOT (Smart IoT — UFRN)** cloud platform, providing reusable primitives for device provisioning, Wi-Fi connectivity, MQTT telemetry, JSON serialization, and time synchronization.

---

## Component Architecture

```mermaid
flowchart TB
    APP["Application (main/main_device.c)"] --> SAIOT["Saiot Component (components/Saiot)"]
    SAIOT --> STRUCT["SaiotStruct — Device & Sensor Models"]
    SAIOT --> WIFI["SaiotWifi — STA / Provisioning"]
    SAIOT --> MQTT["SaiotMqtt — Telemetry Transport"]
    SAIOT --> UTILS["SaiotUtils — Clock, JSON & Helpers"]
```

---

## Repository Layout

| Path | Description |
| :--- | :--- |
| `components/Saiot/` | Top-level SAIOT SDK integration component (`saiot.c`, `include/`) |
| `components/SaiotStruct/` | Core device, sensor, and telemetry C data structures |
| `components/SaiotWifi/` | Wi-Fi connection and provisioning helpers |
| `components/SaiotMqtt/` | MQTT client wrapper for SAIOT broker communication |
| `components/SaiotUtils/` | Utility modules |
| `Omain/` | Reference/legacy prototype modules (`saiotclock.c/h`, `saiotjson.c/h`, `saiotprovision.c/h`, `saiotstruct.c/h`) |
| `testes_library/` | C unit/integration test files (`teste_UUID.c`, `teste_estruturas.c`) |
| `mqtt teste.py` | Python MQTT testing script |

---

## Build & Integration (ESP-IDF)

Copy the `components/Saiot*` directories into your ESP-IDF project's `components/` folder (or build directly):

```bash
idf.py set-target esp32
idf.py build
idf.py -p <PORT> flash monitor
```

---

## License

Released under the [Apache License 2.0](LICENSE).
