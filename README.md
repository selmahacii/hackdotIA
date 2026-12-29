# Guardia

A sensor and a screen that watch over an elderly person living alone. Built for the GoMyCode hackathon, September 2026.

**[Open the demo](https://guardia-psi.vercel.app)**

<img src=".github/assets/poster.svg" width="100%" alt="Guardia. A sensor and a screen that watch over an elderly person living alone. Built for the GoMyCode hackathon, September 2026. An ESP32 board reads pulse, oxygen, movement, temperature and position. The server receives the readings, checks them against rules and opens an alert when one is off. An AI model explains the alert in plain words. If it does not answer, fixed rules take over.">

## How it works

1. An ESP32 board reads pulse, oxygen, movement, temperature and position.
2. The server receives the readings, checks them against rules and opens an alert when one is off.
3. An AI model explains the alert in plain words. If it does not answer, fixed rules take over.

## What is inside

- Firmware in C for the MAX30102, MPU6050, DHT11 and GPS sensors
- Alerts for a suspected fall, pulse, oxygen, temperature or a silent device
- Live dashboard with people, devices, alerts and readings

## Good to know

A hackathon prototype. It is not a medical device.

## Run it

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env
docker compose up -d
python run.py

cd ../Frontend
npm install && npm run dev
```

These commands come from the project files. They have not been tested again for this page.

## Built with

ESP32, MQTT, FastAPI, PostgreSQL, React, Vite, Groq.

---

Made by [Selma Haci](https://github.com/selmahacii).
