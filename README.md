# IoT-Based Ship Engine Monitoring Using KiwisIoT

## Project Overview

This project demonstrates an IoT-based ship engine monitoring system using the NodeMCU ESP8266 and KiwisIoT platform. The system is designed to monitor engine-related operating conditions and transmit sensor information to an online dashboard for remote observation.

The ESP8266 collects data from connected monitoring sensors, processes the readings, and sends the information to KiwisIoT through Wi-Fi, helping users observe ship engine conditions remotely.

## Hardware Components

- NodeMCU ESP8266
- Engine monitoring sensor(s)
- Temperature or vibration sensor(s), depending on the implementation
- Jumper wires
- USB Power supply

## Software Requirements

- Arduino IDE
- ESP8266 Board Package
- Required Sensor Libraries
- KiwisIoT Arduino Library
- KiwisIoT Dashboard

## Circuit Connections

Connect the engine monitoring sensor(s) to the NodeMCU ESP8266 according to the hardware configuration used in the project.

Ensure that sensor output voltages are compatible with the ESP8266's 3.3V GPIO inputs. Use suitable signal conditioning when required.

## Working Principle

The connected sensors collect ship engine-related operating information, such as temperature or vibration, depending on the installed monitoring hardware.

The NodeMCU ESP8266 receives the sensor readings, processes the data, and transmits the information to the KiwisIoT platform through Wi-Fi.

The online dashboard allows users to remotely observe the collected monitoring data and identify changes in engine operating conditions.

## KiwisIoT Dashboard

- Monitor engine-related sensor readings remotely.
- Observe temperature or vibration data when supported by the connected sensors.
- Visualize monitoring information using dashboard widgets.
- Track changes in engine operating conditions.
- Access monitoring information through the cloud dashboard.

## Configuration

Update your Wi-Fi credentials and KiwisIoT Topic ID in the Arduino program.

```cpp
const char* ssid = "YOUR_WIFI_NAME";
const char* pass = "YOUR_WIFI_PASSWORD";
const char* topic = "YOUR_TOPIC_ID";
```

## Applications

- Ship engine condition monitoring
- Marine equipment monitoring
- Engine temperature monitoring
- Vibration monitoring
- Vessel maintenance support
- Marine IoT monitoring systems

## Advantages

- Enables remote observation of engine-related data.
- Reduces dependence on continuous manual checking.
- Supports visibility into changing operating conditions.
- Provides a foundation for future predictive maintenance solutions.

## Limitations and Safety Considerations

- Monitoring accuracy depends on the sensors used.
- Wi-Fi connectivity is required for cloud data transmission.
- Shipboard connectivity may require a suitable network or communication gateway.
- Sensor installation must be suitable for marine operating conditions.
- This educational prototype is not a replacement for certified marine engine monitoring, alarm, or protection systems.

## Future Improvements

- Add multiple temperature sensors to monitor different engine locations.
- Integrate vibration sensors for condition monitoring.
- Add oil pressure and coolant temperature monitoring.
- Include historical charts and maintenance records.
- Add mobile alerts for configurable warning thresholds.
- Integrate cellular or satellite communication through a suitable gateway.
- Develop predictive maintenance features using historical sensor data.

## Conclusion

The IoT-Based Ship Engine Monitoring System demonstrates how IoT technology can support remote observation of marine engine operating conditions.

By combining an ESP8266 NodeMCU, suitable monitoring sensors, and the KiwisIoT cloud dashboard, the project provides an educational foundation for connected marine equipment monitoring.

## Explore KiwisIoT

I use KiwisIoT to connect IoT hardware with a cloud-based dashboard, making it easier to monitor sensor data remotely.

If you are interested in developing your own IoT applications, explore the KiwisIoT platform and its example projects. You can also explore the Arduino library and integration resources to learn how to connect your hardware, transmit sensor data, and build connected monitoring applications.

**Website:** [https://www.kiwisiot.in/](https://www.kiwisiot.in/)

**Example Projects:** [https://github.com/Kiwistron/KiwisIoT-Projects/](https://github.com/Kiwistron/KiwisIoT-Projects/)

**GitHub Repository:** [https://github.com/Kiwistron/KiwisIoT-Projects](https://github.com/Kiwistron/KiwisIoT-Projects)

---

**Note:** This is an educational IoT monitoring concept. Exact sensor models, GPIO connections, and dashboard channel mappings should be confirmed against the actual project hardware and source code before implementation. It must not replace approved ship engine safety or control equipment.
