# FloodSentinel

A water-level monitoring and early-warning system for drainage channels. An ESP32 with an HC-SR04 ultrasonic sensor (simulated in Wokwi) publishes readings over MQTT, and a Python desktop dashboard shows the live level, the warning status, and how fast the water is rising.

This repository holds the dashboard (Milestone 5 of the project). The ESP32 firmware runs in Wokwi.

![Dashboard in NORMAL state](screenshots/1_normal.png)

> All numbers come from a Wokwi simulation. The NORMAL / SIAGA / BAHAYA limits (30 cm and 60 cm) and the rapid-rise threshold (5 cm/min) are simulation parameters, not flood-safety standards, and the system has not been tested in the field.

## How it works

```
 Wokwi ESP32 ──publish──►  HiveMQ broker  ──subscribe──►  paho-mqtt thread
 (HC-SR04)                 broker.hivemq.com:1883              │
                                                               ▼
                                              MessageProcessor (data_handler.py)
                                              JSON validation, field extraction, status
                                                               │  queue.Queue
                                                               ▼
                                              Tkinter main thread (dashboard.py)
                                              root.after() drains the queue
                                              → panels, Matplotlib graph, event log
```

The ESP32 publishes telemetry as JSON about every 2 seconds, a retained status message, and an online/offline Last Will message. The dashboard subscribes to all three and resubscribes automatically after every reconnect.

A few design rules the code sticks to:

- MQTT callbacks never touch Tkinter widgets. Data crosses threads only through a `queue.Queue`, and the GUI polls it with `root.after()`.
- Broker connection and data freshness are shown separately. A connected broker with no new telemetry is marked STALE, the display dims, and the graph is labeled "DATA TIDAK DIPERBARUI" (data not updated), so old readings never look current.
- Missing or broken fields become "n/a". The dashboard never fills a gap with 0 or a normal-looking value, and a failed sensor shows as SENSOR_ERROR.
- The dashboard is read-only. The public broker has no login, so there are no buttons that send commands to the device.

## Warning levels

| Status | Color | Condition |
|---|---|---|
| NORMAL | green | below 30 cm |
| SIAGA (alert) | yellow | 30–60 cm, or rising fast from NORMAL |
| BAHAYA (danger) | red | above 60 cm, or rising fast from SIAGA |
| SENSOR_ERROR | purple | water level unknown |

The dashboard displays the status the ESP32 sends rather than recalculating it.

| Rapid rise to BAHAYA, then the connection drops | Sensor error |
|---|---|
| ![Stale data while reconnecting](screenshots/5_stale_dan_reconnecting.png) | ![Sensor error](screenshots/6_sensor_error.png) |

## Files

| File | Role |
|---|---|
| `main.py` | Entry point, logging, app lifecycle |
| `config.py` | Broker, topics, thresholds, graph and log limits |
| `mqtt_client.py` | paho-mqtt in its own thread, unique client ID, reconnect backoff (1–15 s) |
| `data_handler.py` | JSON validation, normalization, duplicate filtering (no GUI code) |
| `dashboard.py` | Tkinter layout and Matplotlib graph (max 300 points, redrawn at most twice a second) |
| `mqtt_test.py` | Command-line MQTT connection test |
| `simulate_device.py` | ESP32 simulator for testing without Wokwi |

## Running it

Python 3.9 or newer. On Linux, install Tkinter first (`sudo apt install python3-tk`).

```bash
python -m venv venv
# Windows: venv\Scripts\activate    Linux/macOS: source venv/bin/activate
pip install -r requirements.txt

python mqtt_test.py --selftest   # check the broker is reachable
python main.py                   # start the dashboard
```

To try it without Wokwi, point the dashboard and the simulator at the same topic:

```bash
export FS_TOPIC_BASES=floodsentinel/test/sim
python main.py                                   # terminal 1
python simulate_device.py --scenario normal      # terminal 2
```

The simulator also has `siaga`, `bahaya`, `rapid`, `sensor_error`, `invalid`, `dropout`, and `demo` (normal to danger and back) scenarios. Broker host, port, and topics can be overridden with the `FS_BROKER_HOST`, `FS_BROKER_PORT`, and `FS_TOPIC_BASES` environment variables.

The full test procedure, module notes, and troubleshooting table are in [README_ID.md](README_ID.md) (Indonesian).

## Limitations

- Simulation only: no field testing, sensor calibration, or validated flood thresholds.
- The public HiveMQ broker has no authentication or encryption, and QoS 0 messages can be lost on a bad network.

Built by Alfin Geraldine Baya.
