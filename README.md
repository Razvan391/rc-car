# ESP32 RC Drift Car

An all-wheel-drive RC drift car controlled from a phone over WiFi. The ESP32 runs its own WiFi network and web control page, and sends distance and temperature readings back to the phone in real time.

## Demo
[Watch the demo video]([https://youtu.be/XXXX](https://youtube.com/shorts/Cx35SUyRFyM?feature=share))

![Finished car](images/car-final.jpg)

## Features
- Phone control with no router or app: the ESP32 creates a WiFi access point (`DRIFT-CAR`) and serves a web page at `192.168.4.1`.
- Real-time control over WebSocket: drive (reverse/stop/forward) and steering (-100 to +100).
- Three power modes: Comfort (about 40%), Normal (about 70%) and Sport (100%).
- Failsafe: the car stops if no command arrives for 1.2 s.
- Obstacle distance with an HC-SR04 ultrasonic sensor, and board temperature with a DHT22.
- Telemetry sent to the phone at about 5 Hz.
- Power on/off button in the web interface.

## Hardware
| Part | Role 
| ESP32 | Controller, WiFi and web server 
| 2x 6V 2000 RPM DC motors | Traction and steering 
| DC motor driver board | Drives the motors 
| HC-SR04 | Distance sensor 
| DHT22 (AM2302) | Temperature and humidity 
| Buzzer | Sound output 
| Baseus 10000 mAh power bank | Power supply 
| Old toy car body and AWD drivetrain, aluminium RC suspension | Chassis 

## Pinout
| Function | Pin 

| Traction motor (IN1/IN2) | GPIO 23 / 5 
| Steering motor (IN1/IN2) | GPIO 18 / 19 
| Buzzer | GPIO 25 
| Ultrasonic TRIG / ECHO | GPIO 13 / 14 
| DHT22 | GPIO 4 

## Software
- Arduino IDE, ESP32 board package (Arduino-ESP32 v3)
- Libraries: `WiFi.h`, `WebServer.h`, `WebSocketsServer.h`, `DHTesp.h`
- Motors use 20 kHz, 8-bit PWM with signed values (-255 to +255): positive is forward, negative is reverse, and 0 is stop.

## How to run
1. Install the Arduino IDE and the ESP32 board package.
2. Install the libraries above (WebSockets and DHTesp through the Library Manager).
3. Open `drift_car.ino`, select your ESP32 board and upload.
4. Power the car and connect your phone to the WiFi network `DRIFT-CAR`.
5. Open `http://192.168.4.1` in the phone browser and drive.

## How it works
The phone sends JSON over WebSocket, for example `{"type":"ctrl","drv":1,"str":-100}`. The ESP32 stores the latest command, converts it into PWM for the traction and steering motors, applies the power-mode limit, and sends telemetry back about 5 times a second.

## Challenges
- Wheels detaching under hard cornering: fixed with stronger soldering and a better layout.
- Limited space in the body: moved to an external power bank mounted for good weight balance.
- A burnt charging module and display on the controller prototype.
- Web UI too large for a phone screen: fixed with a responsive layout.

## Future work
- Rebuild a physical controller.
- Extend the sensor features.
