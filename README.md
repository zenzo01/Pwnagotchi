# Pwnagotchi Project

## Overview

Pwnagotchi is an open-source, AI-powered Wi-Fi auditing platform built on the Raspberry Pi Zero. It passively captures WPA/WPA2 handshakes from nearby wireless networks and is commonly used by cybersecurity professionals and enthusiasts to learn about wireless security.

### Capabilities

* Passive Wi-Fi network discovery
* WPA/WPA2 handshake capture
* AI-based learning to optimize capture efficiency
* Plugin support and customization
* SSH and Web UI management
* Low-power portable operation
* Linux-based environment for customization and automation

> **Disclaimer:** This project was developed and tested **only in a controlled environment** using my own equipment and authorized networks. It is intended solely for educational purposes and ethical cybersecurity learning.

---

# Hardware & Technologies Used

* **Official SanDisk MicroSD Card (32 GB)**
* **Raspberry Pi Zero WH (Pre-Soldered Header)**
* **2.13" E-Ink Display HAT for Raspberry Pi**
* **Custom 3D Printed Case**
* Raspberry Pi Imager
* Raspberry Pi OS (Pwnagotchi Image)
* SSH
* Web UI
* Hashcat
* Wordlists
* Windows RNDIS USB Ethernet Driver

---

# Features

* Portable Wi-Fi auditing device
* E-Ink display with live status updates
* SSH remote management
* Web-based configuration interface
* Plugin support
* Automatic Wi-Fi scanning
* WPA/WPA2 handshake collection
* Custom configuration and network whitelisting
* Password auditing using Hashcat (authorized networks only)

---

# Development Process

### 1. Preparing the Device

* Inserted the 32 GB SanDisk MicroSD card into my computer using a MicroSD card reader.
* Used **Raspberry Pi Imager** to flash an actively maintained open-source Pwnagotchi operating system image onto the SD card.

### 2. Hardware Assembly

* Connected the 2.13" E-Ink Display HAT to the Raspberry Pi Zero WH.
* Inserted the flashed MicroSD card into the Raspberry Pi.
* Installed everything inside the custom 3D printed case.

### 3. Initial Configuration

* Connected the device to my Windows computer via USB.
* Installed the required **RNDIS driver** so Windows could recognize the Raspberry Pi as a network device.
* Configured the network settings.
* Shared my home internet connection with the Raspberry Pi.

### 4. Device Setup

* Connected to the device using **SSH**.
* Changed the default user password.
* Changed the root password.
* Added my home Wi-Fi network to the whitelist to prevent accidental handshake collection.

### 5. Testing

* Enabled Auto Mode through the Web UI.
* Restarted the device.
* Tested the project using **my own authorized Wi-Fi network**.
* Captured a handshake from the test network.
* Converted the captured handshake into a format compatible with Hashcat.
* Performed password auditing using **Hashcat** and a wordlist against my own network.

---

# What I Learned

This project gave me practical experience with both hardware and software aspects of cybersecurity.

Throughout the development process, I learned about:

* Raspberry Pi hardware and Linux administration
* Flashing and configuring embedded operating systems
* SSH administration and remote device management
* USB RNDIS networking
* Wireless networking fundamentals
* WPA/WPA2 authentication and handshake capture
* Safe Wi-Fi security testing practices
* Network whitelisting and device configuration
* Using Hashcat for password auditing in authorized environments
* Troubleshooting hardware and software integration
* Working with open-source cybersecurity tools

This project significantly improved my understanding of wireless security, embedded Linux systems, and practical cybersecurity workflows while reinforcing the importance of ethical testing and responsible disclosure.

---

# Project Media

## 📷 Photos

<img width="1445" height="1088" alt="image" src="https://github.com/user-attachments/assets/47a949f6-b812-44c3-87a0-9df24feb8f5a" />


---

## 🎥 Demonstration Video

https://github.com/user-attachments/assets/b9c651c9-ae00-4b8f-b036-56fe36905288



