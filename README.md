# 🌾 A.G.R.I. — Advanced Ground Reporting Intelligence

> An IoT-powered smart farming system that uses real-time sensor data, Machine Learning, and a custom API to help farmers make informed, data-driven decisions and solve critical agricultural problems.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Made With](https://img.shields.io/badge/Made%20with-IoT%20%7C%20ML%20%7C%20API-blue)

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Problem Statement](#-problem-statement)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Hardware Components](#-hardware-components)
- [Machine Learning Model](#-machine-learning-model)
- [API Documentation](#-api-documentation)
- [Installation & Setup](#-installation--setup)
- [Project Structure](#-project-structure)
- [Results & Outcomes](#-results--outcomes)
- [Screenshots / Demo](#-screenshots--demo)
- [Future Scope](#-future-scope)
- [Team](#-team)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

---

## 📖 About the Project

**A.G.R.I. (Advanced Ground Reporting Intelligence)** is a final-year major engineering project designed to bridge the gap between traditional farming practices and modern smart agriculture. The system combines **IoT sensors**, a **Machine Learning prediction engine**, and a **custom-built API** to continuously monitor field conditions and deliver actionable insights to farmers in real time.

This project was developed as part of our **B.E./B.Tech Major Project (Part 2)**, building upon the foundation laid in our **Major Project Part 1**. All design documents, reports, and presentations from both phases are included in this repository.

---

## ❗ Problem Statement

Indian (and global) farmers continue to face challenges such as:

- 🌡️ Lack of real-time visibility into soil and environmental conditions
- 💧 Inefficient water usage due to manual irrigation decisions
- 🌱 Poor crop yield prediction leading to financial losses
- 📉 Limited access to data-driven recommendations for fertilization and pest control
- 📵 Absence of affordable, accessible monitoring technology for small and marginal farmers

---

## 💡 Our Solution

A.G.R.I. addresses these problems by deploying low-cost IoT sensor nodes across the field that continuously collect data on **soil moisture, temperature, humidity, and other environmental parameters**. This data is transmitted to a cloud-based backend through a custom REST API, where a trained **Machine Learning model** analyzes the data to generate predictions and recommendations — all accessible through a simple dashboard/mobile interface.

---

## ✨ Key Features

- 📡 **Real-Time Field Monitoring** — Continuous sensor data collection from the ground
- 🤖 **ML-Based Predictions** — Crop health, irrigation needs, and yield forecasting
- 🔗 **Custom REST API** — Seamless communication between hardware, ML model, and frontend
- 📊 **Live Dashboard** — Visual representation of field data and alerts
- 🔔 **Smart Alerts** — Notifications for abnormal conditions (e.g., low soil moisture)
- 🌐 **Scalable Architecture** — Designed to support multiple field nodes
- 💰 **Cost-Effective** — Built using affordable, accessible hardware components

---

## 🏗️ System Architecture

```
[ IoT Sensors ] → [ Microcontroller (ESP32/Arduino) ] → [ API Layer ] → [ ML Model ] → [ Database ] → [ Dashboard / App ]
```

1. **Sensing Layer** – Soil moisture, temperature, and humidity sensors collect ground data.
2. **Communication Layer** – Microcontroller transmits data via Wi-Fi/GSM to the backend API.
3. **Processing Layer** – API receives, validates, and stores data; ML model processes it for predictions.
4. **Presentation Layer** – Dashboard displays insights, alerts, and historical trends to the user.

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Hardware** | ESP32 / Arduino, Soil Moisture Sensor, DHT11/DHT22, GSM/Wi-Fi Module |
| **Backend / API** | Python (Flask/FastAPI) or Node.js |
| **Machine Learning** | Python, Scikit-learn / TensorFlow |
| **Database** | MySQL / MongoDB / Firebase |
| **Frontend / Dashboard** | HTML, CSS, JavaScript / React |
| **Version Control** | Git & GitHub |

> 🔧 *Update this table with the exact frameworks and libraries used in your implementation.*

---

## 🔌 Hardware Components

- ESP32 / Arduino Microcontroller
- Soil Moisture Sensor
- DHT11/DHT22 Temperature & Humidity Sensor
- Wi-Fi / GSM Module for data transmission
- Power Supply (Battery/Solar Panel)
- Jumper Wires & Breadboard / PCB

---

## 🧠 Machine Learning Model

- **Objective:** Predict crop health/irrigation requirement/yield based on sensor data
- **Algorithm Used:** *(e.g., Random Forest, Decision Tree, Linear Regression — update as applicable)*
- **Dataset:** Field-collected sensor data combined with publicly available agricultural datasets
- **Model Evaluation:** Accuracy, Precision, Recall *(add your actual metrics)*

---

## 🔗 API Documentation

The custom-built API handles communication between IoT devices, the ML model, and the dashboard.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/sensor-data` | Receives real-time data from IoT sensors |
| `GET` | `/api/predict` | Returns ML-based prediction/recommendation |
| `GET` | `/api/history` | Fetches historical field data |
| `GET` | `/api/alerts` | Returns active alerts for abnormal conditions |

> 📌 *Update endpoint names and request/response formats to match your actual API implementation.*

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.x
- Node.js (if applicable)
- Arduino IDE
- Git

### Steps

```bash
# Clone the repository
git clone https://github.com/sarfrazkhan66003/A.G.R.I.-Advanced-Ground-Reporting-Intelligence-.git

# Navigate to project directory
cd A.G.R.I.-Advanced-Ground-Reporting-Intelligence-

# Install backend dependencies
pip install -r requirements.txt

# Run the API server
python app.py
```

> 🔧 *Adjust these commands based on your actual project structure and dependencies.*

---

## 📁 Project Structure

```
A.G.R.I.-Advanced-Ground-Reporting-Intelligence-/
│
├── hardware/              # IoT circuit diagrams & firmware code
├── ml_model/              # Machine learning training scripts & model files
├── api/                   # Backend API source code
├── dashboard/             # Frontend dashboard code
├── docs/                  # Project documentation & reports (Major Project 1 & 2)
├── README.md              # Project overview
└── LICENSE
```

---

## 📊 Results & Outcomes

- Successfully built a working IoT prototype capable of real-time field monitoring
- Achieved reliable data transmission from sensor nodes to the cloud backend
- ML model delivered actionable predictions to support farming decisions
- Project presented and evaluated as part of the Final Year Major Project (Part 1 & 2)

---

## 🖼️ Screenshots / Demo

> *Add images/GIFs of your dashboard, hardware setup, and ML output here.*

```
![Dashboard Screenshot](docs/screenshots/dashboard.png)
![Hardware Setup](docs/screenshots/hardware.png)
```

---

## 🚀 Future Scope

- 📱 Dedicated mobile application for farmers
- 🛰️ Integration with satellite/weather APIs for broader environmental data
- 🌍 Multi-language support for regional accessibility
- 🔋 Solar-powered, fully autonomous sensor nodes
- 🧠 Advanced deep learning models for improved prediction accuracy

---

## 👥 Team

| Name | Role |
|---|---|
| **Mohammad Sarfraz Khan** | Project Lead, Machine Learning & API Development |
| *Nabeel Ahmed* | *Generative AI & IOT Development* |
| *Piyush Yadav* | *Backend* |
| *Priyanshu Namdev* | *Documents & Research* |

**Guided by:** *Project Guide  Ravindra Tanvar (HOD of AIDS)*

---

## 🙏 Acknowledgements

We sincerely thank our project guide and the faculty of our department for their continuous guidance and support throughout the development of this project. We also thank our institution for providing the resources and platform to bring this idea to life.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">Made with ❤️ for farmers and the future of agriculture 🌱</p>
