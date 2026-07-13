# ESP32-S3 Hello World

A simple ESP-IDF project to verify the development environment and test the ESP32-S3 development board. This project prints a "Hello World" message over the serial console after booting.

## Prerequisites

* Ubuntu 22.04/24.04
* ESP-IDF v5.5
* ESP32-S3 Development Board
* USB data cable
* Python 3

## Project Structure


hello_world/
├── CMakeLists.txt
├── sdkconfig
├── main/
│   ├── CMakeLists.txt
│   └── hello_world_main.c
├── build/
└── README.md


## Setting Up the Environment

Before building the project, load the ESP-IDF environment:


cd ~/esp/esp-idf
source export.sh


Navigate to the project directory:

```bash
cd ~/esp/projects/hello_world
```

## Build the Project


idf.py build


## Set the Target

If this is the first time building the project, configure it for the ESP32-S3:


idf.py set-target esp32s3


## Flash the Firmware

Replace the serial port if necessary.


idf.py -p /dev/ttyACM0 flash


## Open the Serial Monitor


idf.py -p /dev/ttyACM0 monitor


Exit the monitor using:

Ctrl + ]


## Expected Output


I (xxx) cpu_start: Starting scheduler
Hello world!
Restarting in 10 seconds...


## Clean the Project

Remove build artifacts:


idf.py fullclean


Rebuild:

idf.py build


## Troubleshooting

### Wrong chip detected

If you see:


This chip is ESP32-S3, not ESP32.


Run:


idf.py set-target esp32s3


Then rebuild and flash.

### Serial Port Permission Denied

Add your user to the `dialout` group:


sudo usermod -aG dialout $USER


Log out and log back in before trying again.

### Verify Connected Serial Port


ls /dev/ttyACM*


or


python3 -m serial.tools.list_ports -v


## Development Environment

* **Board:** ESP32-S3 Development Board
* **Framework:** ESP-IDF v5.5
* **Operating System:** Ubuntu
* **Build System:** CMake + Ninja
* **Language:** C

## Author

Aswin
