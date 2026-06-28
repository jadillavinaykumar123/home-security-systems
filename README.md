# 🏠 Arduino Home Security Alarm System

A simple home security alarm system built using an Arduino Uno and a PIR Motion Sensor. When motion is detected, the system activates a buzzer and an LED to alert the user.

---

## 📌 Features

- Motion detection using PIR sensor
- Audible alarm using buzzer
- Visual indication using LED
- Simple and beginner-friendly project
- Low-cost hardware
- Easy to modify and expand

---

## 🛠 Components Required

| Component | Quantity |
|-----------|----------|
| Arduino Uno | 1 |
| PIR Motion Sensor (HC-SR501) | 1 |
| Active Buzzer | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Breadboard | 1 |
| Jumper Wires | Several |
| USB Cable | 1 |

---

## 🔌 Circuit Connections

### PIR Sensor

| PIR Pin | Arduino |
|----------|----------|
| VCC | 5V |
| GND | GND |
| OUT | D2 |

### Buzzer

| Buzzer Pin | Arduino |
|-------------|----------|
| Positive (+) | D8 |
| Negative (-) | GND |

### LED

| LED Pin | Arduino |
|----------|----------|
| Anode (+) | D13 (through 220Ω resistor) |
| Cathode (-) | GND |

---

## 📷 Circuit Diagram

Add your circuit diagram image here.

```
images/circuit_diagram.png
```

Example:

```markdown
![Circuit Diagram](images/circuit_diagram.png)
```

---

## 📁 Project Structure

```
Arduino-Home-Security-Alarm/
│
├── Arduino_Home_Security.ino
├── README.md
├── LICENSE
├── images/
│   └── circuit_diagram.png
└── docs/
```

---

## 🚀 How It Works

1. Power on the Arduino.
2. The PIR sensor initializes (takes around 30–60 seconds).
3. The sensor continuously monitors for motion.
4. When motion is detected:
   - LED turns ON.
   - Buzzer sounds.
5. After a delay, the alarm turns OFF and resumes monitoring.

---

## 💻 Arduino Code

```cpp
int pirPin = 2;
int buzzer = 8;
int led = 13;

void setup() {
  pinMode(pirPin, INPUT);
  pinMode(buzzer, OUTPUT);
  pinMode(led, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  int motion = digitalRead(pirPin);

  if (motion == HIGH) {
    Serial.println("Motion Detected!");
    digitalWrite(led, HIGH);
    digitalWrite(buzzer, HIGH);

    delay(5000);

    digitalWrite(led, LOW);
    digitalWrite(buzzer, LOW);
  } else {
    digitalWrite(led, LOW);
    digitalWrite(buzzer, LOW);
  }

  delay(100);
}
```

---

## ▶️ Getting Started

1. Clone this repository.

```
git clone https://github.com/your-username/Arduino-Home-Security-Alarm.git
```

2. Open the project in the Arduino IDE.

3. Connect the Arduino Uno via USB.

4. Select:
   - Board → Arduino Uno
   - Correct COM Port

5. Upload the code.

6. Wait for the PIR sensor to calibrate.

7. Test by moving in front of the sensor.

---

## 📖 Future Improvements

- GSM SMS Alerts
- Wi-Fi Notifications
- RFID Authentication
- Keypad Password
- LCD Display
- Camera Integration
- Battery Backup
- Mobile App Control
- Door and Window Sensors

---

## 🎯 Applications

- Home Security
- Office Security
- Classroom Demonstration
- College Mini Project
- Motion Detection System
- Smart Home Automation

---

## 📸 Demo

Add screenshots or GIFs here.

```markdown
![Demo](images/demo.gif)
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 youtube
tryittoday-v2v

GitHub: https://github.com/your-username

---

⭐ If you found this project useful, please give it a star!
