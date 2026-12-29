# 🍄 MycoGuard 3D — Smart Mushroom Farm Monitoring & Early Fungus Detection

![Status](https://img.shields.io/badge/Status-Active-emerald?style=flat-square)
![Course](https://img.shields.io/badge/CSE381.8-Embedded%20Systems%20(CO3)-00b4d8?style=flat-square)
![Tech](https://img.shields.io/badge/3D%20Engine-Three.js%20r128-black?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Vercel-000000?style=flat-square&logo=vercel)

<p align="center">
  <img src="screenshots/banner.png" alt="MycoGuard 3D Hero Preview" width="100%" />
</p>

**MycoGuard 3D** is an interactive, realistic 3D embedded systems presentation built with **Three.js** and **Tailwind CSS**. It simulates an ESP32-based closed mushroom growing room designed to prevent *Trichoderma* (green mold) contamination, automate climate control (Humidity, Temperature, $\text{CO}_2$), and provide early visual alerts via an **ESP32-CAM** and **SIM800L GSM** backup.

> **Live Demo:** `[Add Your Vercel Live Link Here]`

---

## 👨‍💻 Project Team

- **Institution:** Southeast University, Department of Computer Science & Engineering (CSE)
- **Course:** CSE381.8 — Introduction to Embedded Systems (CO3)

| Name | Student ID | Role |
| :--- | :--- | :--- |
| **MD. Simamul Islam Shawon** | `2023200000538` | Lead Developer & System Design |
| **[Teammate Name Placeholder]** | `[Student ID]` | Team Member |

---

## 📖 Project Overview

Mushroom farming requires a strictly controlled, sterile environment. Traditional farms face three major challenges:
1. **Manual Inspection Breaks the Seal:** Opening the door lets airborne *Trichoderma* spores inside, contaminating the batch.
2. **Basic Thermo-Hygrometers Lack Automation:** They only show values locally without alerts or actuator control.
3. **Commercial SCADA Systems Are Costly:** Too expensive for small-scale farms and lack visual bag monitoring.

**MycoGuard** solves this with a low-cost (**~8,980 BDT**), closed-door embedded system featuring automated hysteresis climate control, positive-pressure HEPA filtration, and 30-minute visual mold scanning.

---

## ✨ Interactive 3D Presentation Features

The presentation is divided into **6 interactive steps** with full manual camera controls (`OrbitControls`), animated particle flows, and realistic hardware models:

1. **Team Introduction:** Wide exterior 3D view of the enclosed brick mushroom growing room.
2. **Problem Identification:** Farmer opens the door to tend the bags; green airborne spores enter and swirl around inside.
3. **Problem Analysis:** Spores settle and infect a mushroom bag, showing the growth of green mold (*Trichoderma*).
4. **Proposed Solution:** Step-by-step hardware reveal with animated power, $\text{I}^2\text{C}$ data, and relay signal flows, plus an interactive SVG Block Diagram.
5. **Working Process:** Closed-door active control — mist maker fog, HEPA positive-pressure clean air, ESP32-CAM scanning all bags and locking onto the infected bag, and 3D smartphone alert popup.
6. **Expected Outcome:** Farmer enters, removes only the infected bag, exits as the door auto-closes, and the camera glides back inside to showcase the main battery & ESP32 circuit.

---

## 🏗️ System Block Diagram

GitHub automatically renders the Mermaid diagram below:

```mermaid
flowchart TB
    subgraph INSIDE["INSIDE MUSHROOM ROOM (High Humidity, Sealed Environment)"]
        direction LR
        SHT["SHT31 Sensor<br/>Temp & RH (PTFE Filter)"]
        SCD["SCD41 CO₂ Sensor<br/>400–5000 ppm (I²C)"]
        CAM["ESP32-CAM (OV2640)<br/>LED Flash + 30-min Scan"]
        MIST["Ultrasonic Mist Maker<br/>82%–88% RH Control"]
        FAN["HEPA Intake Fan<br/>Positive Pressure Filtered Air"]
    end

    subgraph OUTSIDE["OUTSIDE CONTROL BOX & USER INTERFACE"]
        direction LR
        PSU["Power Supply Unit<br/>12V + 7Ah SLA (~55–60h)"]
        OLED["0.96″ OLED + Buzzer<br/>Outside Door Local UI"]
        ESP["ESP32 DevKit<br/>Main Controller & Wi-Fi<br/>Hysteresis Control Logic"]
        RELAY["Isolated 2-Ch Relay<br/>Optocoupled AC/DC Switching"]
        GSM["SIM800L GSM & Phone<br/>Wi-Fi App + SMS Backup"]
    end

    SHT -->|I²C Data| ESP
    SCD -->|I²C Data| ESP
    CAM -.->|Wi-Fi / HTTP Images| ESP
    PSU -->|12V/5V Power| ESP
    ESP --> OLED
    ESP -->|Control Signal| RELAY
    ESP -->|Alert Cmd| GSM
    RELAY -->|Ch-1 Power| MIST
    RELAY -->|Ch-2 Power| FAN
```

---

## 📸 Screenshots

> *Replace the placeholder paths below after uploading your screenshots to a `screenshots/` folder in your repository.*

| Exterior View (Step 1) | Spore Entry & Infection (Step 2–3) |
| :---: | :---: |
| ![Exterior View](screenshots/step1-exterior.png) | ![Spore Entry](screenshots/step2-spores.png) |

| Realistic Hardware & Data Flow (Step 4) | Active Scanning & Alert (Step 5) |
| :---: | :---: |
| ![Hardware Overview](screenshots/step4-hardware.png) | ![Active Scanning](screenshots/step5-scanning.png) |

| System Block Diagram (Press `D`) | Outcome & Final Circuit View (Step 6) |
| :---: | :---: |
| ![Block Diagram](screenshots/block-diagram.png) | ![Outcome](screenshots/step6-outcome.png) |

---

## 🧰 Hardware Components (Proposed Model)

- **Microcontroller:** ESP32 DevKit (Main controller, hysteresis logic, Wi-Fi)
- **Vision Module:** ESP32-CAM (OV2640) with adjustable bracket & LED flash
- **Environmental Sensors:** SHT31 (Temp/RH with PTFE filter) & SCD41 ($\text{CO}_2$)
- **Humidifier:** Ultrasonic Mist Maker with transparent water tank
- **Air Filtration:** HEPA Intake Fan (7-blade, positive pressure)
- **Actuator Switching:** Isolated 2-Channel Optocoupled Relay Module
- **Communication Backup:** SIM800L GSM Module (SMS alert on Wi-Fi failure)
- **Local Interface:** 0.96″ OLED Display + Buzzer (mounted outside the door)
- **Power Supply:** 12V Adapter + 12V 7Ah SLA Battery (~55–60 hours backup)

---

## ⌨️ Controls & Keyboard Shortcuts

| Key / Action | Function |
| :--- | :--- |
| `Space` / `→` / `PageDown` | Next step / hardware module |
| `←` / `PageUp` | Previous step / hardware module |
| `1` – `6` | Jump directly to Step 1–6 |
| `D` | Toggle animated System Block Diagram |
| `H` | Hide / Show UI (Clean Presentation Mode) |
| `R` | Restart from Step 1 |
| **Mouse Drag / Scroll** | Orbit, pan, and zoom the 3D scene freely |

---

## 🚀 Deploying to Vercel from GitHub

1. **Rename the HTML file** to `index.html` in the root of your GitHub repository so Vercel automatically serves it as the homepage.
2. **Create a `screenshots/` folder** and upload your captured images matching the filenames above (including `banner.png` for the top preview).
3. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: MycoGuard 3D Presentation"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
4. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com) and click **Add New → Project**.
   - Import your GitHub repository.
   - Leave **Framework Preset** as `Other` (static site) and click **Deploy**.
   - Your 3D presentation will be live in seconds!

---

## 🛠️ Built With

- [Three.js (r128)](https://threejs.org/) — 3D rendering, lighting, shadows, and particle systems
- [OrbitControls](https://threejs.org/docs/#examples/en/controls/OrbitControls) — Interactive camera navigation
- [Tailwind CSS](https://tailwindcss.com/) — Glassmorphism UI & HUD styling
- HTML5 Canvas & Inline SVG — Dynamic OLED screen, phone alert UI, and animated block diagram