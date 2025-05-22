Welcome to the IOT_EMASA wiki!
# 🌐 IoT Device Management Project.

This project is composed of two main components: a **API REST** developed in **Django rest Framework** and a **LoRaWAN server**, designed to work together and allow the management, monitoring and communication with IoT devices. The system uses a proprietary protocol, inspired by **OCPP 2.1**, adapted for LoRaWAN networks.

---

## 🚀 Features.

- ✅ Device registration and authentication using **JWT**.
- 📡 Sending and receiving commands for IoT devices via a LoRaWAN server.
- 📊 Real-time device status management and monitoring.
- 🔐 Security based on token-based authentication.
- ⚙️ Scalable architecture using **FastAPI** and **PostgreSQL**.

---

## 🧠 Technologies used.

- Python** - backend API with DJANGO rest Framework and Paho-mqtt.
- PostgreSQL** - relational database.
- Docker** - containers for agile and portable deployment.
- ChirpStack** - LoRaWAN server for network management.
- Dragino** - LoRaWAN compatible devices.
- JWT (JSON Web Tokens)** - secure authentication.

---

## 📁 Project Structure


```bash
/IOT_EMASA
├── /documentation         # A serie of guidelines for the usage and understanding of the system
├── /api-rest-emasa        # API REST con DJANGO rest Framework
│   ├── main.py
│   └── ...
├── /lorawan-server        # Servidor LoRaWAN e integración con ChirpStack
│   └── ...
├── /mqtt-client           # cliente MQTT con paho
│   ├── main.py
│   └── ...
├── /persistance           # Servidor LoRaWAN e integración con ChirpStack
│   └── ...
├── .gitignore
├── LICENSE
├── README.md
└── openapi.json