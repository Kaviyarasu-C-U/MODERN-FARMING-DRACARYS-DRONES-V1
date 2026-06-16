# 🛸 Team Dracarys | Precision Agriculture Drones

Autonomous drone solutions engineered to revitalize modern farming, combat agricultural labor shortages, and restore deteriorating soil quality. By integrating aerial mapping with target-specific application, Team Dracarys brings pesticide use under precise control and maximizes crop yields.

---

## 📋 Table of Contents
1. [Project Overview](#-project-overview)
2. [Precision Agriculture Strategy](#-precision-agriculture-strategy)
3. [Features](#-features)
4. [Project Structure](#-project-structure)
5. [How to View and Run the Web App](#-how-to-view-and-run-the-web-app)
6. [Pricing & Service Plans](#-pricing--service-plans)
7. [Hardware & Spares Specifications](#-hardware--spares-specifications)

---

## 🌟 Project Overview
Traditional farming faces critical challenges:
- **Labor Shortages:** Fewer workers available for high-intensity field management.
- **Soil Degradation:** Excessive, non-targeted pesticide/chemical runoff.
- **Yield Inefficiencies:** Crop stress and diseases discovered too late.

**Dracarys Drones** solves these problems by splitting tasks between two specialized autonomous drone systems communicating via a central command station.

---

## 🎯 Precision Agriculture Strategy

Our ecosystem utilizes a collaborative **Scan-and-Spray** architecture:

```
[ Scan Drone (Surveyor) ] 
       │ 
       ├─► 1. Surveys field (up to 2 acres)
       ├─► 2. Detects crop stress (leaf pigmentation)
       ├─► 3. Creates geolocated treatment map
       │
[ Central Command Station ]
       │
[ Spray Drone (Applicator) ]
       │
       ├─► 1. Receives geocoordinates
       └─► 2. Autonomously sprays targeted plants only
```

1. **Aerial Surveyor (Scan Drone):** Surveys the area using multispectral sensors, identifying stressed crop regions while mapping and navigating around obstacles (trees, poles, power lines).
2. **Precision Applicator (Spray Drone):** Targets only the designated coordinates mapped by the Surveyor, reducing overall chemical use and protecting the environment.

---

## ✨ Features
* **Modern Radial UI:** A beautiful, responsive glassmorphism dark-theme web portal.
* **Drone Parallax Scroll Effect:** Custom scroll listeners dynamically alter the depth-shadow of drone visuals on scroll, creating a highly premium interactive feel.
* **Service Plan Configurator:** Interactive crop set selection listing and pricing schedules.
* **Accessory Storefront:** Showcases drone components (motors, ESCs, props) with a sleek card hover interface.
* **Enquiry System:** Fully structured forms for booking, purchasing, or support requests.

---

## 📂 Project Structure

```text
MODERN-FARMING-DRACARYS-DRONES-V1-main/
│
├── index.html                               # Main entry landing page (Interactive)
├── Team Dracarys _ Precision Agriculture.html # Secondary showcase dashboard 
│
├── Team Dracarys _ Precision Agriculture_files/
│   └── drone .png                           # Hero Drone asset
│
├── both drone.png                           # Dual Drone system showcase
├── scan.png                                 # Scan Drone showcase image
├── agri .png                                # Spray Drone showcase image
├── hobbywing X8.png                         # Motor accessory image
├── 3090 propeller.png                       # Propeller accessory image
└── pixhawk.png                              # Flight Controller accessory image
```

---

## 🚀 How to View and Run the Web App

### Option 1: Direct File Link (Simplest)
Copy and paste this path directly into your Chrome browser URL address bar:
```text
file:///C:/Users/hp/Downloads/MODERN-FARMING-DRACARYS-DRONES-V1-main/MODERN-FARMING-DRACARYS-DRONES-V1-main/index.html
```

### Option 2: Live Server (Development Mode)
Running the project on a local server enables hot-reloading and proper WebSocket connections.

1. **Using VS Code Live Server Extension:**
   - Open the directory in VS Code.
   - Click **Go Live** in the status bar (bottom right).

2. **Using Node.js CLI:**
   - Install Live Server globally:
     ```bash
     npm install -g live-server
     ```
   - Navigate to the folder and start:
     ```bash
     live-server
     ```

---

## 💰 Pricing & Service Plans

| Crop Set | Crops Covered | Precision Plan (No Pesticide) | Precision Plus (With Pesticide) | Annual Subscription |
| :--- | :--- | :---: | :---: | :---: |
| **Set A** (Low Canopy) | Wheat, Pulses, Millets | ₹550 / acre | ₹950 / acre | ₹6,000 - ₹8,000 |
| **Set B** (Medium Canopy) | Paddy, Maize, Soybean | ₹700 / acre | ₹1,100 / acre | ₹8,000 - ₹12,000 |
| **Set C** (Dense Canopy) | Cotton, Vegetables | ₹900 / acre | ₹1,300 / acre | ₹10,000 - ₹15,000 |

---

## 🛠️ Hardware & Spares Specifications
We recommend industrial-grade drone components to assemble or maintain Dracarys systems:

* **Flight Controller:** [Pixhawk Cube Orange](https://discuss.cubepilot.org/) (₹38,000) - Triple-redundant IMU for autonomous waypoint safety.
* **Propulsion:** [Hobbywing X8 Power System](https://www.hobbywing.com/) (₹12,000) - Heavy-lift propulsion with integrated ESC.
* **Propellers:** Hobbywing X8 Propellers (₹2,500) - Durable carbon-fiber composition optimized for agricultural environments.
