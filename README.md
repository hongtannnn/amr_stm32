# AMR Hardware & PCB Design (amr_stm32)

[![Hardware: KiCad](https://img.shields.io/badge/Hardware-KiCad-blue.svg)](https://www.kicad.org/)
[![MCU: STM32](https://img.shields.io/badge/MCU-STM32F405RGT6-green.svg)](https://www.st.com/)
[![Future: ROS 2](https://img.shields.io/badge/Integration-ROS_2_%7C_SLAM-orange.svg)]()

A low-level controller board and hardware system designed as the foundation for an Autonomous Mobile Robot (AMR). The project focuses on real-time task processing, sensor communication, and motor control in preparation for future integration with ROS 2, SLAM algorithms, and autonomous navigation.

| 3D Mechanical Design (Fusion 360) | Real Robot (AMR v1.0) |
| :---: | :---: |
| <img src="amr_fusion.jpg" alt="AMR 3D mechanical design in Fusion 360" width="400"/> | <img src="amr_v1_robot.jpg" alt="AMR v1.0 - Real Robot" width="400"/> |
| *Multi-layer cylindrical chassis designed in Autodesk Fusion 360, housing the Raspberry Pi and controller board, with the 2D LiDAR mounted on the top plate.* | *The assembled robot with a 2D LiDAR on top, a differential-drive base and a rear caster wheel.* |

## 📸 Board Preview

| 3D Render | Bare PCB (Unassembled) | Real Board (Assembled) |
| :---: | :---: | :---: |
| <img src="amr_stm32f405rgt6_pcb.jpg" alt="AMR STM32 3D Render" width="300"/> | <img src="amr_v1.jpg" alt="AMR STM32 Bare PCB" width="300"/> | <img src="amr_board.jpg" alt="AMR STM32 Real Board" width="300"/> |
| *Completed PCB design featuring peripheral connectors, power supply block, and central microcontroller.* | *Newly fabricated AMR v1.0 bare board, showing silkscreen details and routing before component assembly.* | *Actual assembled PCB (AMR v1.0) with all components soldered and ready for testing.* |

## 🔌 AMR Board & Raspberry Pi Connection

| AMR Controller Board & Raspberry Pi 4 |
| :---: |
| <img src="connect_pi.jpg" alt="AMR controller board connected to Raspberry Pi 4 Model B" width="520"/> |
| *Hardware integration test: the AMR v1.0 board powered via XT60 supplies regulated 5V power over USB to the Raspberry Pi 4 Model B.* |

## 🗺️ SLAM & Autonomous Navigation

| SLAM Mapping | Autonomous Navigation |
| :---: | :---: |
| <img src="mapping.jpg" alt="SLAM mapping result in RViz" width="420"/> | <img src="navigation.jpg" alt="Autonomous navigation in a real indoor environment" width="320"/> |
| *2D occupancy grid map built from LiDAR scans, visualized in RViz with the `map` → `odom` → `base_link` TF tree.* | *Real-world test: the robot navigates among obstacles in an indoor room (top), while RViz shows the costmap, inflation zones and the planned path to the goal pose (bottom).* |

## 🚀 Hardware Features

-   **Central Microcontroller (MCU):** Utilizes the **STM32F405RGT6** chip, providing powerful processing capabilities for PID algorithms and high-speed encoder reading.
-   **Industrial-grade Design:** 4-layer layout with dedicated GND and Power (VCC) planes, ensuring Signal Integrity and Electromagnetic Interference (EMI) reduction when operating in environments with electrical motors.

## 🛠 Tools & Software

-   **Hardware Design (EDA):** KiCad
-   **Embedded Programming:** STM32CubeIDE / STM32CubeMX
-   **Mechanical Design (CAD):** Autodesk Fusion 360

## 🎯 Future Roadmap

- [x] Complete basic Firmware: Read encoders, control DC motors via PID (FreeRTOS, 200 Hz control loop).
- [x] Establish a stable UART communication protocol between the STM32 and the Raspberry Pi (binary packets with checksum).
- [x] Integrate the microcontroller into the **ROS 2** network through a custom serial bridge node (`/cmd_vel` ↔ `/odom`).
- [x] Deploy LiDAR and IMU sensors for mapping (SLAM) and navigation.

---
**Author:** Truong Hong Tan (@hongtannnn)  
*Student at the University of Engineering and Technology (UET) - Vietnam National University, Hanoi.*