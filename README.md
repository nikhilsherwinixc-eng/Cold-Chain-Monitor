# Cold-Chain Monitor (IoT capstone)

Monitors the temperature of a vaccine fridge (safe range 2 to 8 °C).
An ESP32 raises a local alarm and streams readings over MQTT to a live dashboard.

## System
![System diagram](docs/img/system-diagram.png)

| Layer | Choice |
|---|---|
| Device | ESP32 + DHT22 + alarm LED (Wokwi simulation) |
| Transport | WiFi + MQTT, topics <base>/reading and <base>/status |
| Dashboard | Static page on GitHub Pages, MQTT over secure WebSocket |

## Dashboard
Live: https://<username>.github.io/cold-chain-monitor/ (add #<your-topic>)
![Dashboard](docs/img/dashboard-alarm.png)

## Run it
1. Copy firmware/secrets.h.example to secrets.h and fill it in.
2. Open the firmware in Wokwi, add the libraries in libraries.txt, press Play.
3. Open the dashboard URL with your topic after the #.

## Secrets
| Item | Where |
|---|---|
| WiFi name/password, MQTT login, topic prefix | firmware/secrets.h (git-ignored) |
| Topic on the dashboard | URL fragment, never in the repo |
| In the repo | secrets.h.example with placeholders only |

Limit: the public broker has no authentication, so the private topic is the
only barrier. Production would use per-device credentials and TLS (port 8883).

## Reliability
| Risk | Mitigation |
|---|---|
| Network down while the fridge fails | Alarm decided on the device, LED works offline |
| Readings lost offline | 50-slot ring buffer, flushed oldest-first, removed only after publish succeeds |
| WiFi/broker drops | Non-blocking reconnect, backoff 5 s to 60 s |
| Firmware hang | 30 s watchdog reboot |
| Device dies silently | MQTT last will publishes "offline" (retained) |
| Stale dashboard | Warning after 15 s without data |
| Sensor glitch / false alarm | NaN readings skipped, alarm needs 3 bad readings, 0.5 °C hysteresis |

## Power
| Measure | Effect |
|---|---|
| CPU 80 MHz, WiFi modem sleep | Lower active current |
| SAMPLE_MS constant | 2 s for the demo, 30 s or more for battery use |
| Deep sleep (not used) | See decision |

Decision: a fridge changes slowly, so a real battery unit would read every
30 to 60 s and deep-sleep between readings. I kept the device awake so the
demo is responsive. Estimate (typical values, verify on real hardware):
80 mA for 5 s plus 0.01 mA for 55 s per minute averages about 6.7 mA,
so a 2000 mAh battery lasts about 12 days, against about a day always on.

## Decisions and limitations
- Local alarm first, network second.
- Buffer is in RAM, so a reboot loses unsent readings.
- QoS 0 only, so delivery is not acknowledged.
- Outage is simulated with a button.
- 
