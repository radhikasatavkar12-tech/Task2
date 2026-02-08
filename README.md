# 🏠 CODTECH Internship – Task 2

## Bluetooth-Controlled Home Automation System Using Arduino

### Internship Program: **CODTECH**

**Task:** Design a Bluetooth-controlled home automation system to switch devices ON and OFF
**Instructions:** Home Automation with Bluetooth
**Deliverables:** Circuit Diagram, Source Code, and Working Demo

---

## 📌 Project Description

This project demonstrates a **Bluetooth-controlled home automation system** using an **Arduino Uno**.
Home appliances are controlled wirelessly using a **Bluetooth module (HC-05)** and a **relay module**.

Users can switch devices **ON and OFF** through a **mobile phone Bluetooth application**, making the system simple, efficient, and user-friendly.

The project fulfills all requirements specified in **CODTECH Internship Task-2**.

---

## 🎯 Objectives

* Control home appliances wirelessly using Bluetooth
* Interface Arduino with a Bluetooth module
* Switch electrical devices ON and OFF using relays
* Demonstrate basic home automation concepts

---

## 🔧 Hardware Components

| Component                            | Quantity    |
| ------------------------------------ | ----------- |
| Arduino Uno                          | 1           |
| HC-05 Bluetooth Module               | 1           |
| Relay Module (1-Channel / 2-Channel) | 1           |
| Electrical Device / Bulb (Demo)      | 1           |
| Jumper Wires                         | As required |
| Breadboard                           | 1           |
| Smartphone (Bluetooth App)           | 1           |

---

## 🔌 Circuit Connections

### HC-05 Bluetooth Module

* **VCC** → 5V (Arduino)
* **GND** → GND (Arduino)
* **TXD** → Arduino Pin **10**
* **RXD** → Arduino Pin **11** *(use voltage divider)*

### Relay Module

* **IN** → Arduino Pin **8**
* **VCC** → 5V
* **GND** → GND

⚠️ **Note:** Handle AC devices carefully.

---

## 🧠 Working Principle

* The smartphone sends commands via Bluetooth
* HC-05 receives the command and forwards it to Arduino
* Arduino processes the received command
* Relay switches the connected device ON or OFF
* Device state changes based on command

---

## 💻 Arduino Source Code

```cpp
int devicePin = 8;
String command = "";

void setup() {
  pinMode(devicePin, OUTPUT);
  Serial.begin(9600);
  Serial.println("Speech / Bluetooth Control Ready");
  Serial.println("Send ON or OFF command");
}

void loop() {
  if (Serial.available()) {
    command = Serial.readStringUntil('\n');
    command.trim();

    if (command == "ON") {
      digitalWrite(devicePin, HIGH);
      Serial.println("Device ON");
    }
    else if (command == "OFF") {
      digitalWrite(devicePin, LOW);
      Serial.println("Device OFF");
    }
    else {
      Serial.println("Wrong Command");
    }
  }
}
```

---

## 🔌 Circuit Diagram

![Circuit Diagram](https://github.com/radhikasatavkar12-tech/Task2/blob/main/task%202.png)

---

## 📟 Output Demonstration

### Serial / Bluetooth Output

```
Speech / Bluetooth Control Ready
Send ON or OFF command
Device ON
Device OFF
```

* Device turns ON when command **ON** is received
* Device turns OFF when command **OFF** is received

---

## 📟 Output Demonstration

![Working Demo](https://github.com/radhikasatavkar12-tech/Task2/blob/main/task%202%20output.png)

---

## ✅ Task Completion Checklist

✔ Bluetooth communication established
✔ Home automation implemented
✔ Device ON/OFF switching
✔ Circuit diagram completed
✔ Working demo verified

---

## 🏁 Conclusion

This project successfully demonstrates a **Bluetooth-controlled home automation system** using Arduino.
It highlights wireless communication, relay control, and automation concepts, fulfilling all requirements of **CODTECH Internship Task-2**.

