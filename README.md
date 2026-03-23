# 🌬️ Smart Ventilation System

## 📌 Overview

The **Smart Ventilation System** is an intelligent environmental control project designed to monitor and regulate air quality, temperature, and airflow automatically. This system ensures proper ventilation in indoor spaces such as homes, gyms, classrooms, and industrial areas.

It uses sensors and a microcontroller to detect environmental conditions and control fans or vents accordingly.

---

## 🚀 Features

* 🌡️ Temperature Monitoring
* 💨 Air Quality Detection (Gas/Smoke)
* 🔄 Automatic Fan Control
* ⚡ Energy Efficient Operation
* 📊 Real-time Data Display (LCD/App)
* 🔔 Alert System for Poor Air Quality

---

## 🛠️ Components Used

* Microcontroller (Arduino / PIC / ESP32)
* Temperature Sensor (LM35 / DHT11 / DHT22)
* Gas Sensor (MQ-2 / MQ-135)
* LCD Display (16x2)
* Relay Module
* Exhaust Fan / Ventilation Fan
* Power Supply
* Connecting Wires & Breadboard

---

## ⚙️ Working Principle

1. Sensors continuously monitor temperature and air quality.
2. Data is sent to the microcontroller.
3. If temperature or gas levels exceed threshold:

   * Fan turns ON automatically.
4. When conditions normalize:

   * Fan turns OFF.
5. System displays real-time data on LCD.

---

## 🔌 Circuit Diagram

*(Add your circuit diagram image here)*

---

## 💻 Code

#include <DHT.h>

#define DHTPIN 2
#define DHTTYPE DHT11
#define GAS_SENSOR A0
#define RELAY 7

DHT dht(DHTPIN, DHTTYPE);

void setup()
{
  Serial.begin(9600);
  pinMode(RELAY, OUTPUT);

  digitalWrite(RELAY, HIGH);   // fan OFF (relay active LOW)
  dht.begin();
}

void loop()
{
  float temp = dht.readTemperature();
  float hum = dht.readHumidity();
  int gasValue = analogRead(GAS_SENSOR);

  // check sensor error
  if (isnan(temp) || isnan(hum))
  {
    Serial.println("DHT sensor error!");
    delay(2000);
    return;
  }

  Serial.println("------ Environment Status ------");

  Serial.print("Temperature: ");
  Serial.print(temp);
  Serial.println(" C");

  Serial.print("Humidity: ");
  Serial.print(hum);
  Serial.println(" %");

  Serial.print("Gas Level: ");
  Serial.println(gasValue);

  // ventilation condition
  if (temp > 47 || gasValue > 450)
  {
    digitalWrite(RELAY,LOW);   // fan ON
    Serial.println("Fan Status: ON (Danger)");
  }
  else
  {
    digitalWrite(RELAY, HIGH );  // fan OFF
    Serial.println("Fan Status: OFF (Normal)");
  }

  Serial.println("-------------------------------");
  delay(2000);
}
---

## 📱 Future Enhancements

* Mobile App Integration
* IoT-based Remote Monitoring
* AI-based Air Quality Prediction
* Voice Control (Alexa / Google Assistant)

---

## 📊 Applications

* 🏠 Smart Homes
* 🏫 Classrooms & Colleges
* 🏭 Industrial Safety Systems
* 🏋️ Gym Ventilation Monitoring

---

## 🧠 Advantages

* Improves air quality
* Reduces human intervention
* Energy saving
* Low cost and scalable

---

## ⚠️ Limitations

* Sensor accuracy may vary
* Requires calibration
* Limited range without IoT

---

## 👨‍💻 Author

**Sahil Baluchand Gulabe**
https://github.com/Sahilgulabe/

---

## 📄 License

This project is open-source and available under the MIT License.

---

## ⭐ Contribute

Feel free to fork this repository and contribute to improve the system!

---
