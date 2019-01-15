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

### Initial Boot / Wifi Setup
1. Connect to Wifi Network bc_wifi_setup
2. Navigate to http://192.168.4.1 in a web browser
3. Enter Wifi SSID, password, and desired hostname for device
4. Wait for device to reboot, connect to http://`<hostname`>