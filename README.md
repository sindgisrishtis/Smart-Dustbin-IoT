**🚮 Smart Dustbin Using Arduino & Ultrasonic Sensor**
A fully automated, contactless smart dustbin using Arduino UNO, Ultrasonic Sensor, and a Servo Motor.
The lid automatically opens when a person approaches and closes after a few seconds — promoting hygiene and automation.

__🛠 Components Used__
Ultrasonic Sensor (HC-SR04)
Measures distance by sending sound waves and receiving the echo.
Arduino UNO
Microcontroller board used to read sensor data and control the servo.
9V Battery
Provides power to the circuit.
9G Servo Motor
Rotates to open and close the dustbin lid.
Connecting Wires
Used for all circuit connections.
Dustbin
The physical container whose lid is automated.

__⚙️ Working Principle__
The Ultrasonic Sensor continuously measures the distance between the sensor and any approaching object.
When an object (hand) is detected within 50 cm, Arduino triggers the servo motor.
The servo rotates 90 degrees, opening the dustbin lid.
After a few seconds, the servo rotates back, closing the lid.
This ensures a contactless, hygienic waste disposal system.

__▶️ How to Run the Project__
Build the circuit as per the diagram.
Open Arduino IDE.
Select the board: Arduino UNO.
Upload the provided .ino file.
Power using a 9V battery or USB cable.
Move your hand near the sensor → the lid opens automatically.

__📂 Project Structure__
Smart-Dustbin-IoT/
│
├── code/
│   └── smart_dustbin.ino
│
├── images/
│   └── circuit-diagram.png
│
├── README.md

__🤝 Contributing__
Contributions are welcome!
If you'd like to improve the project:
Fork the repository
Create a new branch
Commit your updates
Open a Pull Request
You can contribute by:
Improving the code
Adding IoT features (ESP32)
Designing a mobile app for it
Improving documentation

__⭐ Future Enhancements__
Add WiFi using ESP32
Push bin status to cloud dashboard
Add battery monitoring
Integrate load cell sensor
Add LED or buzzer alerts

**📬 Contact**
For queries or collaboration:
Srishti S Sindgi
📧 Email: sindgisrishtis@gmail.com
🔗 GitHub: https://github.com/sindgisrishtis

