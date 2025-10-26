# Raspberry Pi IoT Project

A comprehensive IoT project using Raspberry Pi for home automation, sensor monitoring, and data logging with Python, MQTT protocol, and cloud integration.

## Overview

This project demonstrates building a complete IoT solution using Raspberry Pi as the central controller. It features real-time sensor monitoring, automated control systems, and cloud connectivity for remote access and data analytics.

## Features

### Hardware Integration
- **Temperature & Humidity Monitoring**: DHT22 sensor integration
- **Motion Detection**: PIR sensor for automated lighting and security
- **Light Control**: Relay modules for controlling appliances
- **Camera Module**: Live streaming and motion-triggered recording
- **GPIO Control**: Managing multiple sensors and actuators

### Software Capabilities
- **Real-time Monitoring**: Live sensor data collection and visualization
- **MQTT Protocol**: Lightweight messaging for IoT communication
- **Cloud Integration**: Data storage and remote access via AWS IoT / Azure IoT Hub
- **Web Dashboard**: Real-time monitoring interface
- **Automated Rules**: Trigger-based automation (if-then logic)
- **Data Logging**: Historical data storage and analysis
- **Notifications**: Email/SMS alerts for critical events

## Technologies Used

- **Hardware**: Raspberry Pi 4, DHT22, PIR sensor, Relay modules, Camera module
- **Python 3.x** - Main programming language
- **MQTT (Paho)** - Message broker for IoT communication
- **Flask** - Web framework for dashboard
- **SQLite/InfluxDB** - Time-series data storage
- **AWS IoT Core / Azure IoT Hub** - Cloud platform
- **GPIO Library** - Hardware interface
- **Chart.js** - Data visualization

## System Architecture

```
[Sensors] --> [Raspberry Pi] --> [MQTT Broker] --> [Cloud Platform]
                    |                                      |
                    v                                      v
              [Local Storage]                      [Web Dashboard]
                    |                                      |
                    +-------> [Data Analytics] <-----------+
```

## Project Structure

```
raspberry-pi-iot/
├── src/
│   ├── sensors/
│   │   ├── temperature.py
│   │   ├── motion.py
│   │   └── camera.py
│   ├── controllers/
│   │   ├── relay_control.py
│   │   └── automation.py
│   ├── mqtt/
│   │   ├── publisher.py
│   │   └── subscriber.py
│   └── web/
│       ├── app.py
│       └── templates/
├── config/
│   ├── mqtt_config.yaml
│   └── iot_rules.json
├── data/
├── docs/
│   ├── hardware_setup.md
│   ├── wiring_diagram.png
│   └── api_documentation.md
├── tests/
├── requirements.txt
└── README.md
```

## Hardware Setup

### Components Required

1. Raspberry Pi 4 (2GB+ RAM recommended)
2. DHT22 Temperature & Humidity Sensor
3. PIR Motion Sensor
4. 5V Relay Module (2-4 channels)
5. Raspberry Pi Camera Module v2
6. Breadboard and jumper wires
7. Power supply (5V 3A)

### Wiring Diagram

*Detailed wiring diagrams available in `/docs/wiring_diagram.png`*

## Software Installation

1. Set up Raspberry Pi OS
```bash
sudo apt-get update
sudo apt-get upgrade
```

2. Install Python dependencies
```bash
pip install -r requirements.txt
```

3. Configure MQTT broker (Mosquitto)
```bash
sudo apt-get install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
```

4. Set up cloud connection (AWS IoT example)
- Create IoT Thing in AWS console
- Download certificates
- Configure in `config/mqtt_config.yaml`

5. Run the application
```bash
python src/main.py
```

## Usage

### Starting the System
```bash
python src/main.py
```

### Accessing the Dashboard
Open browser and navigate to:
```
http://raspberry-pi-ip:5000
```

### MQTT Topics
- `home/temperature` - Temperature readings
- `home/humidity` - Humidity readings
- `home/motion` - Motion detection events
- `home/lights/control` - Light control commands

## Automation Rules Example

```json
{
  "rule_1": {
    "trigger": "temperature > 30",
    "action": "turn_on_fan",
    "notification": true
  },
  "rule_2": {
    "trigger": "motion_detected && time > 22:00",
    "action": "send_alert",
    "notification": true
  }
}
```

## Features Roadmap

- [ ] Machine learning for predictive automation
- [ ] Voice control integration (Alexa/Google Home)
- [ ] Mobile app for iOS and Android
- [ ] Energy consumption monitoring
- [ ] Multi-room support with multiple Raspberry Pi nodes
- [ ] Advanced data analytics and reporting

## Troubleshooting

**Sensor not responding:**
- Check wiring connections
- Verify GPIO pin numbers in configuration
- Test sensor with standalone script

**MQTT connection failed:**
- Verify broker is running: `sudo systemctl status mosquitto`
- Check network connectivity
- Validate credentials in config file

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request with detailed description

## License

MIT License

## Acknowledgments

- Raspberry Pi Foundation for excellent hardware and documentation
- Eclipse Paho for MQTT client library
- Community contributors and testers

## Contact

For questions or collaboration, please open an issue or reach out via GitHub.
