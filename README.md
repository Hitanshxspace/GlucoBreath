# GlucoBreath

A real-time glucose monitoring dashboard that connects to a GlucoBreath ESP device over WebSocket.

## Features
- Live WebSocket connection to GlucoBreath device (`ws://192.168.4.1:81`)
- Demo mode with simulated readings when no device is connected
- Glucose trend chart with time-window tabs
- Sensor data panel (MQ2, MQ135, acetone, temp, humidity)
- Reading history table with classification badges
- Multi-account login system

## Deploy

This is a static single-file app — no build step needed.

### Vercel (via Git)
1. Push this repo to GitHub
2. Import the repo at [vercel.com/new](https://vercel.com/new)
3. Vercel auto-detects the static config — click **Deploy**

### Local
Just open `index.html` in a browser.

## Device Setup
Connect your device to the same WiFi network as the GlucoBreath hotspot (`192.168.4.1`), then click **Connect** in the dashboard.
