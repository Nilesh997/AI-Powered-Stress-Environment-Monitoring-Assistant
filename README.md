# AI-Powered Stress & Environment Monitoring Assistant

This project is an **AI-powered chatbot and IoT system** that helps users track stress and environmental conditions in real time.  
It uses **ESP32 sensors** (GSR, DHT11, DS18B20, OLED) to collect data and a **Flask + Gemini AI backend** to analyze readings and provide personalized recommendations.

---

## 🚀 Features
- 📊 Monitors **stress (GSR), body temperature, room temperature, and humidity**.  
- 🤖 AI-powered chatbot gives **personalized suggestions & advice** based on sensor data.  
- 🖥️ Flask server stores latest readings and communicates with ESP32 + web UI.  
- 📡 ESP32 displays **real-time data + AI summary** on OLED.  
- 🌍 Can be extended for **health monitoring, smart rooms, or wellness apps**.

---

## 🛠️ Tech Stack
- **Hardware**: ESP32, GSR sensor, DHT11, DS18B20, OLED (U8glib)  
- **Backend**: Python, Flask, Google Gemini API  
- **Communication**: REST API (JSON)  
- **Frontend**: Simple web UI (Flask templates)

---

## ⚡ How to Run
### 1. ESP32 Setup
- Flash `esp32.ino` to ESP32 using Arduino IDE.  
- Update WiFi SSID & password inside the code.  
- Update server URL (`http://<your-laptop-ip>:5000/api/sensor`).  

### 2. Flask Server
```bash
# Clone repo
git clone https://github.com/Nilesh997/AI-Powered-Stress-Environment-Monitoring-Assistant.git
cd AI-Powered-Stress-Environment-Monitoring-Assistant

# Install dependencies
pip install flask flask-cors requests

# Set Gemini API Key
export GEMINI_API_KEY="your_api_key_here"

# Run server
python server.py
