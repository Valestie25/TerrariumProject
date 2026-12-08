[README.md](https://github.com/user-attachments/files/36023477/README.md)
# Terrarium Project — IoT Environmental Monitor

IoT system that monitors the environment of a reptile terrarium (temperature, humidity and air quality), stores the readings in a database and exposes them through a REST API. It also sounds an alarm when it detects smoke or poor air quality.

> University project (Universidad Tecnológica de Tijuana). It covers the full IoT pipeline: sensor → microcontroller → MQTT → database → API.

## Architecture

```
[DHT11 + gas sensor]
        │
   ESP8266 (NodeMCU) ──MQTT publish──▶ Public broker (HiveMQ)
        │                                     │
     Buzzer alarm                     Python subscriber
                                              │
                                        MySQL (terrarium)
                                              │
                                     PHP REST API (JSON)
```

## Components

| File | What it does |
|---|---|
| `TerrariumFull.ino` | ESP8266 firmware. Reads the DHT11 (temperature/humidity) and an analog gas/air-quality sensor every 12 s, publishes the readings as JSON over MQTT and turns on a buzzer when air quality crosses a threshold. It also listens on a control topic to switch the on-board LED. |
| `LAB_12.py` | Python MQTT subscriber. Receives the JSON readings and inserts them into MySQL. |
| `Terraro.sql` | MySQL schema: `Terrarium` and `Values_R` (temperature, humidity, air quality, timestamp). |
| `index.php`, `utils.php`, `config.php` | PHP REST API using PDO: `GET` all readings or one by `id`, plus `POST`, `PUT` and `DELETE`. |

## Tech stack
- **Hardware:** ESP8266 (NodeMCU), DHT11, analog gas sensor, buzzer
- **Firmware:** Arduino (C++), `PubSubClient`, `DHT` library
- **Messaging:** MQTT (HiveMQ public broker)
- **Back-end:** Python 3 (`paho-mqtt`, `pymysql`), PHP (PDO)
- **Database:** MySQL

## Example MQTT message
```json
{"n": "<node-id>", "ToC": 24.50, "RH": 61, "Air0": 312}
```

## Running it locally
1. **Database:** create the database and tables from `Terraro.sql` in MySQL.
2. **Firmware:** open `TerrariumFull.ino` in the Arduino IDE, install the ESP8266 board package plus the `PubSubClient` and `DHT` libraries, set your Wi-Fi network and MQTT topics, and upload it to the board.
3. **Subscriber:** `pip install paho-mqtt pymysql`, set your database credentials in `LAB_12.py` and run `python3 LAB_12.py`.
4. **API:** set your credentials in `config.php` and serve the folder with PHP (`php -S localhost:8000`). Then open `GET /index.php` or `GET /index.php?id=1`.

## Known limitations / next steps
This was a learning project. If I rebuilt it today I would:
- Move credentials (Wi-Fi, database) to environment variables or a config file excluded from Git
- Use parameterized queries in the Python subscriber and in the API's `PUT`
- Fix the temperature/humidity variable mapping in the firmware
- Align the API's `POST` fields with the `Values_R` table
- Use a private, authenticated MQTT broker
- Add a dashboard with live charts
