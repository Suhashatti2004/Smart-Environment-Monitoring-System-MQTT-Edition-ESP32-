# Smart-Environment-Monitoring-System-MQTT-Edition-ESP32-
An ESP32-based IoT node that reads temperature &amp; humidity from a DHT11 sensor and ambient light from an LDR, then publishes telemetry to an MQTT broker (Emsol IoTx / ThingsBoard compatible topic). Includes buzzer alerts for low light and robust Wi‑Fi + MQTT connection handling.

🔖 Project Highlights
Sensor stack: DHT11 (temperature & humidity) + LDR (ambient light)
Telemetry transport: MQTT using PubSubClient (lightweight, reliable pub/sub)
Authentication: Uses device access token as MQTT client ID / username (ThingsBoard style)
Local alert: Buzzer sounds when environment is too dark
Non-blocking loop with periodic sensor reads (every 2 seconds)
Wi‑Fi event callbacks to improve reconnection robustness

📁 Files in repository
├── esp32_mqtt_env_node.ino # Main Arduino sketch (MQTT edition)
├── LICENSE
├── README.md # This file
└── docs/
└── wiring_diagram.png # (optional) recommended wiring

🔌 Hardware Required
ESP32 development board
DHT11 sensor (DATA → GPIO 4)
LDR (voltage divider) → ADC1_CH6 (GPIO 34)
Buzzer (GPIO 5) — use transistor if needed
Breadboard, jumper wires, resistor for LDR divider

Suggested wiring summary
DHT11 VCC → 3.3V
DHT11 GND → GND
DHT11 DATA → GPIO 4

🧩 Software / Library Dependencies
ESP32 Arduino core
DHT.h (DHT sensor library)
PubSubClient.h (MQTT client)
ArduinoJson.h (JSON helpers)
WiFi.h (ESP32 Wi-Fi)
Install via Arduino Library Manager or PlatformIO.

Configuration
Update the top of the sketch with your Wi‑Fi and MQTT credentials:
char ssid[] = "YOUR_SSID";
char pass[] = "YOUR_PASSWORD";
const char* mqtt_server = "54.251.153.72";
const int mqtt_port = 1883;
const char* accessToken = "<YOUR_DEVICE_TOKEN>"; // used as MQTT client ID / username
const char* telemetryTopic = "v1/devices/me/telemetry"; // ThingsBoard-style topic

📡 How it works (high level)
setup() initializes serial, sensors, I/O, Wi‑Fi event handlers, and sets the MQTT server.
The device attempts to connect to Wi‑Fi. Event callbacks update wifi_status.
In loop():
If Wi‑Fi is connected but MQTT is not, reconnectMQTT() attempts a connection using the access token.
client.loop() is called to service the MQTT client.
Every interval (default 2s) the code reads DHT11 and LDR values, triggers buzzer logic, and publishes telemetry JSON to the configured MQTT topic if both Wi‑Fi and MQTT are connected.

Telemetry JSON example:
{"temperature":"25.50","humidity":"45.20","brightness":"78.34"}

✅ Advantages (MQTT Edition)
Efficient transport: MQTT is lightweight, low bandwidth, and ideal for IoT
Compatible with ThingsBoard/Emsol IoTx: Uses device token & telemetry topic pattern
Lower server overhead compared to HTTP polling
Better for many devices: Broker handles scaling and retained messages
Non-blocking client loop: client.loop() allows background handling of keepalive and incoming messages

⚠️ Disadvantages & Known Limitations
No TLS: Current setup uses plain MQTT (port 1883). For production, use MQTT over TLS (port 8883).
DHT11 limitations: Low accuracy and slow sampling compared to modern sensors
Simple reconnect strategy: reconnectMQTT() blocks while retrying; consider exponential backoff and scheduling
No persistent offline storage: Telemetry missed when offline is not cached
Hard-coded credentials: Credentials in source code are insecure — consider secure storage or provisioning

🛠 How to Build & Deploy
Open the sketch in Arduino IDE or PlatformIO and select an ESP32 board.
Install libraries: DHT sensor library, PubSubClient, ArduinoJson.
Update Wi‑Fi and MQTT credentials in the sketch.
Upload the sketch and open Serial Monitor at 115200 baud.

🐞 Debugging Tips
Serial logs show Wi‑Fi connection progress and MQTT states — inspect for errors
If DHT reads fail frequently, try powering the sensor from 3.3V and ensure proper wiring
If MQTT connect fails, verify the broker IP/port and that access token is accepted
Use an MQTT client (MQTT.fx, mosquitto_sub, or MQTT Explorer) to inspect published messages
LDR and fixed resistor to create a voltage divider; center tap → GPIO 34 (ADC1_CH6)

Buzzer → GPIO 5 (use transistor driver if buzzer draws > 20 mA)
