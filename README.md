# 💊 Medicine Reminder System (ESP8266)

This project is a medicine reminder system built using an ESP8266 (NodeMCU), a servo motor, a buzzer, and an LED.
It connects to Wi-Fi, fetches the current time using NTP, and alerts you to take your medicine at a predefined time by sounding the buzzer, lighting up the LED, and opening a servo-controlled medicine box when you press a button.

---

## ⚡ Features

* ⏰ Time-based medicine alert
* 🔔 Buzzer + 💡 LED notification
* 📦 Servo opens/closes medicine box
* 🛑 Button to dismiss alarm
* 🌐 Real-time clock via NTP

---

## 🛠️ Hardware

* ESP8266 (NodeMCU)
* Servo motor
* Buzzer
* LED
* Push button

| Component | Pin |
| --------- | --- |
| Buzzer    | D5  |
| Button    | D6  |
| LED       | D7  |
| Servo     | D3  |

---

## 🚀 Usage

1. Update your Wi-Fi credentials in the code:

   const char* ssid = "YOUR_WIFI";
   const char* password = "YOUR_PASS";

2. Upload to ESP8266.
3. Alarm time can be changed in:

    if (hour == 20 && minute == 50) { ... }
   
4. Press the button when the alarm rings → stops buzzer & opens box.

---
