# ESP32 AI Rover

An ESP32-based mobile robot/rover equipped with sensors (ultrasonic, etc.) and controlled via an interactive web interface.

---

## File Structure & Contents

### 1. Controllers & Web Interface
* **[controller_11.4.html](./controller_11.4.html)**: The web-based controller dashboard that allows real-time control, video/telemetry display, and sensor readout interface for the rover.

### 2. Device Firmware / Source Code
* **[dev1_working_with_ulta.txt](./dev1_working_with_ulta.txt)**: Firmware code version 1 featuring ultrasonic sensor (`ulta`) distance measurement and obstacle avoidance controls.
* **[dev2_working_all_sens.txt](./dev2_working_all_sens.txt)**: Firmware code version 2 incorporating all integrated sensors on the rover.

### 3. Documentation
* **[Major_project_report_B13.pdf](./Major_project_report_B13.pdf)**: Complete academic project report describing the design, components, implementation, and results of Group B13.

### 4. Media & Screenshots
* **Physical Assembly Images (`IMG_*.jpg`)**: Real-world photos showing the hardware structure, ESP32 wiring, and chassis layout.
* **Controller Interface Screenshots (`Screenshot_*_com.android.chrome.jpg`)**: Android Chrome browser screenshots showing the responsive mobile Web UI controls for steering, throttle, and sensor monitoring.

---

## Key Features
* **ESP32 Wi-Fi Control**: Operates as a local web server, hosting a control panel accessible from any mobile or desktop web browser.
* **Ultrasonic Obstacle Detection**: Prevents collisions by measuring distance to objects and automatically halting or routing.
* **Telemetry Dashboard**: Displays live sensor readings on the custom web dashboard.