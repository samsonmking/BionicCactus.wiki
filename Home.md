## Software Setup
These are the steps for getting a new BionicCactus installation up and running.

### Installation
1. Install [PlatformIO](https://docs.platformio.org/en/latest/installation.html)
2. Build and Upload
```bash
platformio run --target upload
```
To run in simulation mode with only the ESP8266 (no PCB connected) change Settings.hpp
```c++
#define SIMULATED false
```
to
```c++
#define SIMULATED true
```

### First Boot / Wifi Setup
1. Connect to Wifi Network bc_wifi_setup.
![Wifi Config Page](https://raw.githubusercontent.com/samsonmking/BionicCactus/master/images/bc_wifi.png)
2. Navigate to http://192.168.4.1 in a web browser.
3. Enter Wifi SSID, password, and desired hostname for device.
4. Wait for device to reboot.
5. Connect to original Wifi network.
6. Connect to http://`<hostname`> or use your router to find the IP Address of the BionicCactus device.

### Calibration
1. [Calibrate the soil moisture sensor](https://github.com/samsonmking/BionicCactus/wiki/Soil-Sensor-Calibration)
2. [Calibrate the water level sensor](https://github.com/samsonmking/BionicCactus/wiki/Water-Level-Sensor-Calibration)
3. [Calibrate the pump](https://github.com/samsonmking/BionicCactus/wiki/Pump-Calibration)

### Configure Settings
1. [Setup Watering System](https://github.com/samsonmking/BionicCactus/wiki/Watering-System-Settings)
2. [Setup Lighting System](https://github.com/samsonmking/BionicCactus/wiki/Light-Settings)
3. [Setup Email Notifications](https://github.com/samsonmking/BionicCactus/wiki/Email-Notifications)