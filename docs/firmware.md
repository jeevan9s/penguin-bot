# Firmware Reference

Firmware is written in C++ using the Arduino framework via PlatformIO. Sources are in [`firmware/src`](../firmware/src).

## Architecture

The firmware has three layers:

| Layer | Responsibility |
|---|---|
| HAL drivers | Abstract interfaces for hardware components |
| Core engine | State definitions and locomotion controllers |
| Networking | Telemetry delivery to the GUI |

## Driver Abstraction

Hardware drivers abstract motors and sensors. Each driver exports a class with a consistent shape:

```cpp
class Driver {
  public:
    Driver(uint8_t pin);
    bool begin();
    Data read(); // return type unique to hardware
    void run();
};
```

ToF, IMU, and camera drivers export reads. Actuator drivers export runs; the DC motor driver exports encoder reads.

Drivers are instantiated in `main.cpp` and invoked by the scheduler for telemetry and by the locomotion engine for motor control.

## State and System Definitions

The firmware defines the following data shapes for all system objects.

<details>
<summary>IMUData</summary>

```cpp
struct IMUData
{
  float accX; // g
  float accY;
  float accZ;

  float gyX; // dps
  float gyY;
  float gyZ;

  float temp; // C

  Rotation angles;
};
```

</details>

The source definitions also include:

```cpp
struct Rotation
{
    float pitch;
    float roll;
    float yaw;
};

struct BattData
{
    float voltage;
    float SOC;
    bool connected;
};

struct MotorData
{
    long position; // encoder ticks
    float RPM;
    bool running;
};

struct TOFData
{
    float proximity; // distance reading in mm
    bool obstacleDetected; // true based on threshold set in MotionConfig
};
```

`PenguinState` acts as the global state for telemetry lookup and velocity controllers:

```cpp
struct PenguinState
{
    IMUData imu;
    BattData battery;
    TOFData sensL;
    TOFData sensM;
    TOFData sensR;
    MotorData motorL;
    MotorData motorR;
};

extern PenguinState penguin_state;
```

`PenguinCommands` is observed by locomotion controllers and updated by motion primitives:

```cpp
struct PenguinCommands
{
    float forwardRPM;
    float turnRPM;
    float targetPitch;
    float leftHipMicroseconds;
    float rightHipMicroseconds;
};
```

The `WheelTargets` intermediate splits differential-drive speed into left/right targets:

```cpp
struct WheelTargets
{
    float leftRPM;
    float rightRPM;
};
```

## Controllers and Locomotion

The locomotion layer manages low-level movement without deciding when a routine should execute. It applies autonomous commands produced by the behaviour layer and adjusts motion accordingly.

A PID utility class calculates error as target setpoint minus measured process variable, then applies correction from proportional, integral, and derivative terms:

$$u(t) = K_p e(t) + K_i \int_{0}^{t} e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

The locomotion layer defines two controllers:

| Controller | Input | Output |
|---|---|---|
| Balance | Target pitch | Optimal RPM |
| Velocity | Target RPM | Optimal PWM |

The balance controller uses IMU pitch rate as the derivative term in the PID equation. Velocity control splits target RPM into differential-drive inputs for separate left and right controllers:

$$v_{\text{lr}} = v_{\text{fwd}} - v_{\text{turn}} + v_{\text{corr}}$$

The locomotion engine wraps these controllers in an update method that observes `PenguinCommands` and applies the result. Hip motors are also driven there for stance adjustment.

## Behaviour

The behaviour layer provides the building blocks of movement:

- Motion primitives: movement actions.
- Routines: sequences of motion primitives.

Primitives update `PenguinCommands` and form key positions and stances. Routines are sequences tracked using a step counter and a non-blocking timer. Transitions are smoothed using linear interpolation.

The routine class exports an `update` method for switching between routines. Behaviour currently runs a default cycling routine with obstacle avoidance using ToF sensors and reverse primitives.

Available motion primitives include `stand`, `squat`, `leanFWD`, `leanREV`, `leanLeft`, `leanRight`, `stop`, `pivot`, `driveFWD`, `driveREV`, `turnLeft`, and `turnRight`.

## Networking

The HTTP and WebSocket networking layer uses an asynchronous HTTP server. `ESPAsyncWebServer.h` is wrapped in `HTTPServer`, which implements `begin()` and `update()` methods for initializing WebSocket connections and sending telemetry packets.

The payload is serialized into a `JsonDocument` before streaming.

### Telemetry Packet

The firmware packet contains:

| Group | Fields |
|---|---|
| Motor data | RPM, position, running |
| IMU data | Pitch, roll, yaw, three-axis acceleration |
| ToF data | Per-sensor proximity in mm, obstacle-detected state |
| Battery data | SOC, connected |

The dashboard connects to `ws://${ip}/ws`. `Telemetry::serialize()` emits a timestamp plus these JSON objects:

```json
{
  "timestamp": 0,
  "imu": {
    "pitch": 0.0,
    "roll": 0.0,
    "yaw": 0.0,
    "accX": 0.0,
    "accY": 0.0,
    "accZ": 0.0,
    "temp": 0.0
  },
  "battery": {
    "voltage": 0.0,
    "SOC": 0.0,
    "connected": false
  },
  "sensL": { "proximity": 0.0, "obstacleDetected": false },
  "sensM": { "proximity": 0.0, "obstacleDetected": false },
  "sensR": { "proximity": 0.0, "obstacleDetected": false },
  "motorL": { "position": 0, "RPM": 0.0, "running": false },
  "motorR": { "position": 0, "RPM": 0.0, "running": false }
}
```

Payload updates are orchestrated by the scheduler:

| Component | Update frequency | Period |
|---|---:|---:|
| IMU | 100 Hz | 10 ms |
| Motors | 50 Hz | 20 ms |
| ToF sensors | 25 Hz | 40 ms |
| Battery | 2 Hz | 500 ms |

### HTTP and MJPEG Stream

The camera captures JPEG frames and exposes them at:

```text
http://<controller-ip>/stream
```

The endpoint uses `multipart/x-mixed-replace` with a `frame` boundary. The dashboard uses it directly as an `<img>` source.

Capture configuration:

| Setting | Value |
|---|---|
| Frame size | VGA, 640 x 480 |
| Pixel format | JPEG |
| JPEG quality | 10 |
| Frame buffers | Two, using `CAMERA_GRAB_LATEST` |
| Frame delay | Approximately 30 ms |

Each request owns its stream state and releases the frame buffer after sending or client disconnect. Camera initialization must complete before the HTTP server is used.

The root endpoint `http://<controller-ip>/` returns `penguin --online` as a connectivity check.

## GUI

The dashboard is a local Next.js web application. It displays:

- Live camera feed
- Three.js board visualization driven by IMU data
- Proximity data visualization
- Speedometer view for motor data

The application listens to the WebSocket payload and populates the corresponding dashboard objects.
