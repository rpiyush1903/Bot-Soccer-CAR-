# Bot-Soccer-CAR-
car to play football .
# BotSoccer-CAR

An ultra-low-latency, high-performance **WiFi-Controlled Omni-Directional Robotic Framework** developed as the official benchmark platform for the **BotSoccer** flagship tournament. The competition was organized and hosted by the **Electrical and Electronics Engineering Society (EEESoc)** during **Pantheon**, the national-level technical fest of **Birla Institute of Technology (BIT), Mesra**.

While participants competed with various designs, this codebase was engineered by the society's technical leadership to serve as an optimized, high-reliability reference standard for the tournament. It bridges modern full-stack web technologies with low-level embedded hardware design, leveraging an **ESP32 microcontroller** functioning as a standalone Asynchronous Web Server and a dedicated **L298N H-Bridge Motor Driver** circuit configuration to achieve real-time, zero-lag vehicular control entirely within a local client-server topology.

---

## 🛠️ System Architecture & Core Concept

Standard hobbyist RF/Bluetooth modules or traditional synchronous HTTP network architectures introduce noticeable latency (lag)—a critical disadvantage in competitive, high-stakes environments like BotSoccer.

To provide a flawless reference architecture, this system resolves those challenges by utilizing:

1. **Local Access Point (Soft-AP Topology):** The ESP32 hosts its own localized IEEE 802.11 b/g/n wireless network, operating entirely independently of external routers or internet dependency.
2. **Asynchronous HTTP Engine:** Driven by the `ESPAsyncWebServer` core, handling multi-client request pooling concurrently without impeding underlying real-time hardware execution threads.
3. **Full-Duplex Persistent WebSockets:** Establishes a permanent TCP link channel between the client browser interface and the microcontroller kernel, shrinking command latency down to sub-milliseconds.

---

## ⚙️ Hardware & Pin Configuration

The firmware operates on a multi-motor differential control configuration utilizing an L298N Dual H-Bridge topology to execute complete 360° omni-directional planar movement metrics.

### Microcontroller Pin Map

The following hardware GPIO matrix mapping coordinates control signal vectors to the motor driver inputs:

| Motor Identifier | Embedded Channel Input 1 (IN1) | Embedded Channel Input 2 (IN2) |
| --- | --- | --- |
| 🏎️ **FRONT_RIGHT_MOTOR** | GPIO 16 | GPIO 17 |
| 🏎️ **BACK_RIGHT_MOTOR** | GPIO 18 | GPIO 19 |
| 🏎️ **FRONT_LEFT_MOTOR** | GPIO 27 | GPIO 26 |
| 🏎️ **BACK_LEFT_MOTOR** | GPIO 25 | GPIO 33 |

### Circuit Topology Guidelines

* **Common Grounding Strategy:** Ensure the ESP32 logic ground (`GND`) and the high-current L298N motor driver ground are tied together cleanly to establish a common reference point and prevent signal float.
* **Decoupling & Isolation:** Use an isolated power configuration (e.g., dedicated Li-ion cell bank for motors vs. logic power line regulation) to isolate volatile back-EMF spikes generated under instantaneous high-inertia reverse operations.

---

## 💻 Technical Implementation Deep-Dive

### 📡 Asynchronous Non-Blocking Processing

Standard synchronous architectures execute requests linearly; the main system thread halts execution until data buffers are fully transmitted. This implementation utilizes event-driven callbacks. The `loop()` method contains only client cleanup tasks, while hardware control and server routes fire strictly on asynchronous event flags:

```cpp
void loop() 
{
  ws.cleanupClients(); // Keeps the memory footprint optimized by parsing dead TCP sockets
}

```

### ⚡ Sub-Millisecond WebSockets

Communication overhead is minimized by bypassing massive HTTP headers for every command. Instead, a light 1-byte control payload (values `0` through `10`) is pushed directly over an open text frame:

```cpp
void onWebSocketEvent(AsyncWebSocket *server, AsyncWebSocketClient *client, AwsEventType type, ...) 
{                      
  switch (type) 
  {
    case WS_EVT_DISCONNECT:
      processCarMovement("0"); // Fail-safe system: Automatically stops vehicle if connection drops
      break;
    case WS_EVT_DATA:
      // Real-time packet capture and direct translation to motor metrics
      ...
  }
}

```

### 💾 PROGMEM Embedded UI Layer

To maintain lightning-fast response times and absolute portability, the entire Control GUI (HTML5 structure, advanced interactive CSS transitions, and Native WebSocket JavaScript event listeners) is baked inside the ESP32's **Flash Memory** via the `PROGMEM` keyword. This ensures no SD-card lag or heavy external asset calls occur during execution.

---

## 🕹️ Directional Vector Control Matrices

The vehicle features custom kinematics that map discrete integer inputs directly into physical wheel rotational profiles:

* **`1` (UP) / `2` (DOWN):** Uniform forward/reverse H-bridge state configurations across all four quadrant actuators.
* **`3` (LEFT) / `4` (RIGHT):** Differential diagonal vector inversion mapping for sharp lateral strafing maneuvers.
* **`5` to `8` (DIAGONALS):** Dual-quadrant lock matrices, killing two motors while accelerating opposing wheel vectors to enable smooth diagonal sweeps.
* **`9` (TURN_LEFT) / `10` (TURN_RIGHT):** Instant inverse polarity on left vs. right banks to enable zero-radius pivots.

---

## 🚀 Setting Up the Repository & Deployment

### Dependencies

Before compiling the firmware stack via the Arduino IDE or PlatformIO, ensure the following core extensions are installed in your workspace directory:

1. `ESPAsyncWebServer`
2. `AsyncTCP` (For ESP32 core compile) or `ESPAsyncTCP` (For ESP8266 compatibility)

### Installation

1. Clone this repository directly into your local machine setup:
```bash
git clone https://github.com/your-username/Bot-Soccer-CAR.git

```


2. Place the schematic diagrams, PCB images, and design layout assets inside a `/hardware` root folder within the directory structure to maintain high clarity.
3. Open the main `.ino` configuration file inside your workspace.
4. Set up your targeted access credentials inside the configuration block:
```cpp
const char* ssid     = "MyWiFiCar";
const char* password = "12345678";

```


5. Compile and flash the codebase into the target ESP32 module using standard flashing tools.
6. Connect your controller terminal to the specified Access Point SSID and open the default gateway target: `[http://192.168.4.1](http://192.168.4.1)` inside any web browser window.

---

## 🌟 Acknowledgments

Developed and optimized as the operational benchmark architecture for the **BotSoccer** arena challenges during **Pantheon, BIT Mesra**. Designed and maintained with strict professional engineering standards by the **EEESoc Technical Committee**.
