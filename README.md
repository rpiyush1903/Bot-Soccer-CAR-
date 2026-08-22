# Bot-Soccer-CAR

A WiFi-controlled, omni-directional robotic car built for BOT-SOCCER, the flagship robotics tournament organized by the Electrical and Electronics Engineering Society (EEESoc) at BIT Mesra's annual tech fest, Pantheon.

This design was built by the EEESoc Technical Team to give teams a reliable, low-latency benchmark to work from. It runs on an ESP32 microcontroller and is controlled from a browser over WebSockets for near-instant response.

## Why this design

A Regular RF or Bluetooth control, and standard HTTP requests, both have some lag something that matters a lot in a fast match. To keep response times low, the car uses:

- A local WiFi network hosted directly by the ESP32, so no router or internet is needed
- An asynchronous web server, which handles multiple connections without slowing down
- A persistent WebSocket connection between the browser and the car, keeping command delay to a minimum

## Hardware

Four motors are controlled through an L298N dual H-Bridge driver, wired as follows:

| Motor | IN1 | IN2 |
|---|---|---|
| Front Right | GPIO 16 | GPIO 17 |
| Back Right | GPIO 18 | GPIO 19 |
| Front Left | GPIO 27 | GPIO 26 |
| Back Left | GPIO 25 | GPIO 33 |

A couple of wiring notes:

- Connect the ESP32's ground to the L298N's ground so both share a common reference.
- Power the motors and the logic circuit separately (for example, a dedicated battery for the motors) to keep back-EMF spikes from affecting the microcontroller.

## How it works

The main loop only handles cleanup of disconnected clients. All the actual control logic runs through event callbacks, so nothing blocks:

```cpp
void loop() {
  ws.cleanupClients();
}
```

Commands are sent as a single byte (0–10) over the WebSocket connection instead of full HTTP requests, which keeps things fast. If the connection drops, the car stops automatically as a safety measure.

The entire control interface — HTML, CSS, and JavaScript — is stored in the ESP32's flash memory, so there's no dependency on an SD card or external files.

## Controls

Command values map to movement like this:

- `1` / `2` — Forward / backward
- `3` / `4` — Strafe left / right
- `5–8` — Diagonal movement
- `9` / `10` — Rotate left / right in place

## Getting started

1. Install the `ESPAsyncWebServer` library, along with `AsyncTCP` (for ESP32) or `ESPAsyncTCP` (for ESP8266).
2. Clone this repository:
   ```
   git clone https://github.com/your-username/Bot-Soccer-CAR.git
   ```
3. Put your schematics and PCB files in a `/hardware` folder for easy reference.
4. Open the `.ino` file and set your WiFi credentials:
   ```cpp
   const char* ssid = "MyWiFiCar";
   const char* password = "12345678";
   ```
5. Flash it to your ESP32.
6. Connect to the car's WiFi network and open `http://192.168.4.1` in a browser to control it.

## Credits

Built and by the EEESoc Technical Team at BIT Mesra .
