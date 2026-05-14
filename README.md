# 🤖 Robótica Educativa con ESP32 — Placa FAN IoT

<div align="center">

![ESP32](https://img.shields.io/badge/ESP32-Espressif-red?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino_IDE-2.x-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-green?style=for-the-badge)
![Proyectos](https://img.shields.io/badge/Proyectos-11-blue?style=for-the-badge)
![Nivel](https://img.shields.io/badge/Nivel-Básico_→_IoT-orange?style=for-the-badge)

**Colección de proyectos educativos para la placa FAN IoT (ESP32)**  
Diseñados para talleres de robótica, secundaria técnica y formación maker.

[Ver proyectos básicos](#-proyectos-básicos) · [Ver proyectos avanzados](#-proyectos-avanzados) · [Ver proyectos IoT](#-proyectos-iot) · [Guía completa](#-documentación)

</div>

---

## 📋 Descripción

Este repositorio contiene **11 proyectos de robótica educativa** organizados en tres niveles de dificultad, todos diseñados específicamente para la placa **FAN IoT** — una placa ESP32 desarrollada en Misiones, Argentina, con sensores y periféricos integrados que elimina la necesidad de conexiones externas en los proyectos de nivel básico.

### ¿Por qué la placa FAN IoT?

La placa integra en un solo PCB todo lo necesario para aprender robótica y IoT sin cables sueltos, reduciendo errores de conexión y tiempo de preparación en el aula.

---

## 🔌 Hardware integrado en la placa FAN IoT

| # | Componente | GPIO / Protocolo | Descripción |
|---|-----------|-----------------|-------------|
| 1 | Microcontrolador ESP32 | — | ESP32-WROOM-32, 240MHz, Wi-Fi + BT |
| 2 | Sensor de luz TEMT6000 | GPIO39 (ADC) | Fototransistor de luz ambiente |
| 3 | Sensor T/H HTU21D | I2C (0x40) | Temperatura y humedad relativa |
| 4 | Sensor Tilt BL2500 | GPIO14 | Inclinación y vibración |
| 5 | NeoPixel ×4 | GPIO27 | LEDs RGB inteligentes WS2812B |
| 6 | Buzzer pasivo | GPIO12 | Generación de tonos con `tone()` |
| 7 | Pantalla OLED 128×64 | I2C (0x3C) | Display SSD1306 |
| 8 | Pulsador Izquierdo | GPIO0 | Entrada digital con pull-up |
| 9 | Pulsador Medio | GPIO15 | Entrada digital con pull-up |
| 10 | Pulsador Derecho | GPIO13 | Entrada digital con pull-up |
| 11 | Batería LiPo 3.7V 700mAh | JST trasero | Alimentación portable |
| 12 | Puerto panel solar | JST trasero | Carga solar de la batería |
| 13 | Expansión de pines | Lateral | 5V, 3.3V, GND, GPIO, SDA, SCL |
| 14 | Puerto RJ9 | GPIO4 / I2C | Conexión de módulos externos |

---

## 🟢 Proyectos Básicos

> Sin conexiones externas · GPIO, sensores y periféricos integrados · 1-2 sesiones

### B1 — Semáforo de luz ambiental
**Sensores usados:** TEMT6000 · NeoPixel ×4 · OLED · Pulsador Medio

El nivel de luz ambiente controla el color y cantidad de NeoPixels encendidos, simulando un semáforo inteligente. La OLED muestra el porcentaje de luz en tiempo real.

**Conceptos:** `analogRead`, `map()`, `Adafruit_NeoPixel`, `U8g2`, `millis()`

```
📁 basico/B1_semaforo_luz/B1_semaforo_luz.ino
```

---

### B2 — Estación de confort
**Sensores usados:** HTU21D · NeoPixel ×4 · Buzzer · Pulsador Izquierdo

Lee temperatura y humedad por I2C y clasifica el ambiente en zonas (frío / óptimo / calor). Los NeoPixels cambian de color y el buzzer alerta cuando el confort es bajo.

**Conceptos:** `Wire.h`, `Adafruit_HTU21DF`, `tone()`, protocolo I2C, estados con `enum`

```
📁 basico/B2_estacion_confort/B2_estacion_confort.ino
```

---

### B3 — Piano de gestos
**Sensores usados:** Tilt BL2500 · Buzzer · NeoPixel ×4 · Pulsadores L/M/R

Cada pulsador toca una nota musical diferente. La inclinación de la placa activa una cuarta nota. Los NeoPixels iluminan con un color único por nota.

**Conceptos:** `digitalRead`, `tone()` / `noTone()`, interrupciones, arrays de frecuencias

```
📁 basico/B3_piano_gestos/B3_piano_gestos.ino
```

---

### B4 — Monitor de batería
**Sensores usados:** GPIO36 (ADC batería) · NeoPixel ×4 · OLED · Buzzer · Pulsador Derecho

Mide el voltaje de la batería LiPo mediante el ADC interno, muestra el porcentaje con barra gráfica en la OLED y emite alertas sonoras al llegar a nivel crítico.

**Conceptos:** ADC → voltaje (divisor resistivo ×2), `constrain`, barra gráfica OLED, debounce

```
📁 basico/B4_monitor_bateria/B4_monitor_bateria.ino
```

---

## 🟣 Proyectos Avanzados

> Lógica compleja · Sin Wi-Fi · millis(), máquina de estados, gestión de energía · 2-4 sesiones

### A1 — Datalogger portátil
**Sensores usados:** HTU21D · TEMT6000 · OLED · Pulsadores L/M/R · NeoPixel

Registra temperatura, humedad y luz en arrays circulares. La OLED muestra gráficas de historial navegables con los tres pulsadores, alternando entre vista numérica y gráfica.

**Conceptos:** `millis()`, buffer circular, gráfica de barras en U8g2, máquina de estados

```
📁 avanzado/A1_datalogger/A1_datalogger.ino
```

---

### A2 — Lámpara inteligente solar
**Sensores usados:** TEMT6000 · GPIO36 (batería) · NeoPixel ×4 · Panel solar · Deep sleep

La lámpara detecta oscuridad con el TEMT6000 y enciende los NeoPixels automáticamente. Usa deep sleep para minimizar el consumo y el panel solar para recargar la batería.

**Conceptos:** `esp_deep_sleep_start()`, `RTC_DATA_ATTR`, GPIO wakeup, PWM dimmer, gestión energía

```
📁 avanzado/A2_lampara_solar/A2_lampara_solar.ino
```

---

### A3 — Consola de minijuegos
**Sensores usados:** Tilt BL2500 · OLED · Buzzer · NeoPixel ×4 · Pulsadores L/M/R

Menú interactivo con al menos un minijuego de esquivar obstáculos. El sensor Tilt funciona como joystick, el buzzer produce efectos de sonido y los NeoPixels muestran las vidas restantes.

**Conceptos:** máquina de estados, game loop con `millis()`, sprites en U8g2, ISR pulsadores

```
📁 avanzado/A3_consola_juegos/A3_consola_juegos.ino
```

---

## 🟦 Proyectos IoT

> Wi-Fi · MQTT · Node-RED · Deep sleep avanzado · GPS · 3-5 sesiones

### I1 — Monitor ambiental IoT
**Sensores usados:** HTU21D · TEMT6000 · OLED · NeoPixel · Buzzer

Publica temperatura, humedad y luz a un broker MQTT cada 5 segundos en formato JSON. Node-RED recibe los datos y los muestra en un dashboard con alertas configurables por umbral.

**Conceptos:** `WiFi.h`, `PubSubClient`, MQTT pub/sub, `ArduinoJson`, Node-RED flows

```
📁 iot/I1_monitor_ambiental/I1_monitor_ambiental.ino
```

> ⚙️ **Configurar antes de compilar:** editar `SSID`, `PASS` y `BROKER` en el sketch.

---

### I2 — Nodo domótico FAN IoT
**Sensores usados:** HTU21D · TEMT6000 · Tilt · NeoPixel · OLED · Buzzer

Control bidireccional: la placa publica estados de sensores y recibe comandos remotos para controlar el color de los NeoPixels y el buzzer. Incluye OTA para actualizar el firmware por Wi-Fi y NTP para timestamps.

**Conceptos:** MQTT retain + LWT, `ArduinoOTA`, `configTime` NTP, JSON bidireccional, Home Assistant / Blynk

```
📁 iot/I2_nodo_domotico/I2_nodo_domotico.ino
```

> ⚙️ **Configurar antes de compilar:** editar `SSID`, `PASS`, `BROKER` y los topics MQTT.

---

### I3 — Estación solar autónoma
**Sensores usados:** HTU21D · TEMT6000 · GPIO36 (batería) · Panel solar · OLED · NeoPixel

Nodo IoT de bajo consumo: lee sensores, envía telemetría completa (incluyendo voltaje de batería y conteo de boots) y duerme durante N minutos. Las variables persisten en memoria RTC entre ciclos.

**Conceptos:** `RTC_DATA_ATTR`, deep sleep + MQTT burst, Wi-Fi reconexión rápida, payload con `delta` y `retain`

```
📁 iot/I3_estacion_solar/I3_estacion_solar.ino
```

---

### I4 — Boya ambiental con GPS
**Sensores usados:** HTU21D · TEMT6000 · OLED · NeoPixel · Buzzer + **GPS Neo-6M (externo)**

Combina los sensores de la FAN IoT con un módulo GPS externo conectado al UART2. Envía coordenadas + datos ambientales a un servidor web que los renderiza en un mapa Leaflet.js interactivo con popups.

**Conceptos:** `TinyGPS++`, tramas NMEA, `HardwareSerial`, HTTP POST JSON, Leaflet.js / OpenStreetMap

```
📁 iot/I4_boya_gps/I4_boya_gps.ino
```

> ⚙️ **Hardware externo requerido:** módulo GPS Neo-6M conectado a GPIO16 (RX) y GPIO17 (TX).

---

## 📚 Documentación

La guía completa en formato Word incluye para cada proyecto:
- Tabla de pines detallada
- Código comentado paso a paso
- Rúbrica de evaluación de 100 puntos (3 niveles: básico / medio / avanzado)

📄 [`docs/Guia_Robotica_FAN_IoT.docx`](docs/Guia_Robotica_FAN_IoT.docx)

---

## ⚙️ Configuración del entorno

### 1. Instalar Arduino IDE 2.x
Descargar desde [arduino.cc/en/software](https://www.arduino.cc/en/software)

### 2. Agregar soporte para ESP32
En **Archivo → Preferencias → URLs adicionales** agregar:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
Luego en **Herramientas → Placa → Gestor de placas** buscar `esp32` e instalar el paquete de **Espressif**.

### 3. Configuración de la placa
| Parámetro | Valor |
|-----------|-------|
| Placa | ESP32 Dev Module |
| Upload Speed | 115200 |
| Flash Frequency | 80MHz |
| Partition Scheme | Default 4MB with spiffs |
| Puerto | El COM/ttyUSB que aparece al conectar |

### 4. Instalar librerías
En **Herramientas → Gestor de librerías** instalar:

| Librería | Versión recomendada | Uso |
|----------|-------------------|-----|
| `Adafruit NeoPixel` | ≥ 1.11 | LEDs RGB |
| `U8g2` | ≥ 2.35 | Display OLED |
| `Adafruit HTU21DF` | ≥ 1.0 | Sensor T/H |
| `PubSubClient` | ≥ 2.8 | Cliente MQTT |
| `ArduinoJson` | ≥ 6.21 | JSON |
| `TinyGPS++` | ≥ 1.0 | Parser GPS |

---

## 📁 Estructura del repositorio

```
robotica-faniot-esp32/
│
├── README.md
│
├── basico/
│   ├── B1_semaforo_luz/
│   │   └── B1_semaforo_luz.ino
│   ├── B2_estacion_confort/
│   │   └── B2_estacion_confort.ino
│   ├── B3_piano_gestos/
│   │   └── B3_piano_gestos.ino
│   └── B4_monitor_bateria/
│       └── B4_monitor_bateria.ino
│
├── avanzado/
│   ├── A1_datalogger/
│   │   └── A1_datalogger.ino
│   ├── A2_lampara_solar/
│   │   └── A2_lampara_solar.ino
│   └── A3_consola_juegos/
│       └── A3_consola_juegos.ino
│
├── iot/
│   ├── I1_monitor_ambiental/
│   │   └── I1_monitor_ambiental.ino
│   ├── I2_nodo_domotico/
│   │   └── I2_nodo_domotico.ino
│   ├── I3_estacion_solar/
│   │   └── I3_estacion_solar.ino
│   └── I4_boya_gps/
│       └── I4_boya_gps.ino
│
└── docs/
    └── Guia_Robotica_FAN_IoT.docx
```

---

## 🗺️ Secuencia pedagógica sugerida

```
Sesiones 1-2  →  B1 + B2   Familiarización con GPIO, ADC y sensores I2C
Sesiones 3-4  →  B3 + B4   Pulsadores, buzzer, lógica de control
Sesiones 5-7  →  A1 + A2   millis(), arrays, deep sleep, energía
Sesiones 8-10 →  A3        Máquina de estados, game loop
Sesiones 11-13→  I1 + I2   Wi-Fi, MQTT, Node-RED, primeros pasos IoT
Sesiones 14-16→  I3 + I4   Proyectos integradores y presentación final
```

---

## 🔒 Seguridad

> ⚠️ **Nunca subas credenciales reales al repositorio.**

Todos los sketches de proyectos IoT usan placeholders:
```cpp
const char* SSID   = "TU_RED_WIFI";
const char* PASS   = "TU_CONTRASENA";
const char* BROKER = "IP_DEL_BROKER";
```
Reemplazalos localmente antes de cargar el código a tu placa.

---

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Si querés agregar un proyecto, corregir un error o mejorar la documentación:

1. Hacé un fork del repositorio
2. Creá una rama: `git checkout -b feature/nuevo-proyecto`
3. Hacé commit de tus cambios: `git commit -m "Agrega proyecto: nombre"`
4. Pusheá la rama: `git push origin feature/nuevo-proyecto`
5. Abrí un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la licencia **MIT**. Podés usarlo, modificarlo y distribuirlo libremente con atribución.

---

<div align="center">

Desarrollado con ❤️ para la comunidad educativa de Misiones, Argentina  
**Placa FAN IoT — Hecho en Misiones**

</div>
