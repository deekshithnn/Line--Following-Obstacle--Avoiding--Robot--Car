🤖 Line Following & Obstacle Avoiding Robot Car

A multifunctional autonomous robot car that combines line-following and obstacle-avoidance capabilities. The robot follows a predefined path using IR line sensors while an ultrasonic sensor detects obstacles and helps the robot navigate safely.

📸 Project
Autonomous robot car prototype combining line tracking and obstacle detection.

🚀 Features
🛣️ Automatic line following
🔍 Ultrasonic obstacle detection
🔄 Servo-controlled ultrasonic scanning
🚗 Autonomous movement
↩️ Automatic left/right navigation
🛑 Obstacle detection and avoidance
📡 IR sensors for line detection
⚙️ Motor-driver-based DC motor control
🔋 Battery-powered operation
🧰 Components
Component	Quantity
Arduino-compatible Microcontroller	1
HC-SR04 Ultrasonic Sensor	1
SG90 Servo Motor	1
IR Line Sensors	2
DC Gear Motors	2
Motor Driver	1
Robot Chassis	1
Wheels	2
Battery	1
Jumper Wires	As required
🧠 Working Principle

The robot has two main operating functions:

1. 🛣️ Line Following

The IR sensors are positioned near the bottom/front of the robot.

They detect the contrast between the line and the surrounding surface.

        LINE
         │
         ▼
     ─────────
        🤖
      ◉     ◉
   IR Sensor IR Sensor

Based on the sensor readings:

Both sensors detect the line → Move forward
Left sensor detects the line → Adjust toward the left
Right sensor detects the line → Adjust toward the right
Neither sensor detects the line → Search for the line
2. 🚧 Obstacle Avoidance

The HC-SR04 ultrasonic sensor measures the distance to objects in front of the robot.

The sensor is mounted on a servo motor, allowing the robot to scan different directions.

When an obstacle is detected within the configured distance, the robot:

Stops
Scans the surrounding area
Determines a clearer direction
Turns accordingly
Continues line following
🔄 Overall Control Logic
                START
                  │
                  ▼
          Initialize Sensors
                  │
                  ▼
          Check Obstacle
                  │
          ┌───────┴───────┐
          │               │
        CLEAR           OBSTACLE
          │               │
          ▼               ▼
   Read Line Sensors     STOP
          │               │
          ▼               ▼
   Determine Direction   Scan Area
          │               │
          ▼               ▼
     Drive Motors      Select Path
          │               │
          └───────┬───────┘
                  │
                  ▼
          Continue Operation
🏗️ System Architecture
              ┌─────────────────┐
              │  HC-SR04 Sensor │
              └────────┬────────┘
                       │
                       ▼
                  ┌─────────┐
                  │         │
 IR Line Sensors ─►│ Arduino │◄─ Servo Motor
                  │         │
                  └────┬────┘
                       │
                       ▼
                ┌─────────────┐
                │ Motor Driver│
                └──────┬──────┘
                       │
                 ┌─────┴─────┐
                 ▼           ▼
             Left Motor   Right Motor
💻 Software
Development Environment
Arduino IDE
Embedded C / Arduino C++
Main Control Functions

The software controls:

IR line sensor readings
Ultrasonic distance measurement
Servo positioning
Motor direction
Obstacle detection
Line-following corrections
📁 Repository Structure
Line-Following-Obstacle-Avoiding-Robot/
│
├── README.md
│
├── src/
│   └── robot_car.ino
│
├── circuit/
│   └── circuit_diagram.png
│
├── images/
│   └── robot.jpg
│
└── video/
    └── demo.mp4
⚙️ Setup
Assemble the robot chassis.
Mount the IR line sensors at the front/bottom of the robot.
Mount the HC-SR04 ultrasonic sensor on the servo motor.
Connect the motors to the motor driver.
Connect the motor driver to the microcontroller.
Connect the IR sensors, ultrasonic sensor, and servo.
Connect the battery supply.
Upload the Arduino program.
Place the robot on a track with a visible line.
Test line following and obstacle avoidance.
🧪 Testing

The project can be tested in stages:

Test 1 — Line Following

Verify that the robot correctly detects and follows the line.

Test 2 — Obstacle Detection

Place an object in front of the robot and verify that the ultrasonic sensor detects it.

Test 3 — Obstacle Avoidance

Verify that the robot stops, scans, and changes direction when an obstacle is detected.

Test 4 — Combined Operation

Run the robot on a line-following track containing obstacles and verify that it can recover and continue following the line.

🔮 Future Improvements
🎯 PID-based line following
📷 ESP32-CAM vision-based navigation
📱 Bluetooth/Wi-Fi control
🧭 MPU6050-based orientation
🗺️ Autonomous mapping
🔋 Battery monitoring
🧠 AI-based obstacle detection
⚡ Better motor control using PWM
📊 Real-time sensor monitoring
🎥 Demo

Deekshith N N

Electronics & Communication Engineering

Areas of Interest
Embedded Systems
Robotics
STM32
ESP32
Embedded C
VLSI & Verilog
IoT
⭐ Support

If you find this project useful, consider giving the repository a ⭐ Star on GitHub.

📜 License

This project is open-source and intended for educational and learning purposes.
