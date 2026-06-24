# 🔐 Cybersecurity Lab — Task 2: Build Your Personal Cybersecurity Lab

> **Internship Task** | Maincrafts Technology | Ethical Hacking & Cybersecurity  
> **Status:** ✅ Completed

---

## 📌 Overview

This project documents the complete setup of a **safe, isolated cybersecurity practice environment** built on a personal computer using virtualization. The lab serves as the foundation for all future pentesting tasks including vulnerability assessment, web application testing, exploitation practice, and incident response.

---

## 🏗️ Lab Architecture

```
+------------------------------------------+
|         Your Computer (Host System)       |
|                                          |
|   └── VirtualBox / VMware                |
|         ├── Kali Linux    (Attacker VM)  |
|         └── DVWA / Juice Shop (Target)   |
|                                          |
|   Networks:                              |
|     • NAT        → Internet Updates      |
|     • Host-Only  → Isolated Lab Traffic  |
+------------------------------------------+
```

---

## 🎯 What I Built

| Component | Details |
|-----------|---------|
| **Attacker Machine** | Kali Linux (VirtualBox VM) |
| **Target Application** | OWASP Juice Shop via Docker |
| **Network Type** | NAT + Host-Only (192.168.56.0/24) |
| **Virtualization** | VirtualBox |

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| VirtualBox | Virtualization platform |
| Kali Linux | Attacker machine |
| OWASP Juice Shop | Vulnerable web app target |
| DVWA | Alternative vulnerable target |
| Docker | Juice Shop deployment |
| Nmap | Network discovery & scanning |
| Burp Suite | Web traffic interception |
| Wireshark | Packet capture & analysis |

---

## 📋 Step-by-Step Setup

### Step 1 — Install VirtualBox
```bash
# Download from: https://www.virtualbox.org/wiki/Downloads
# Create Host-Only Network → Enable NAT
```

### Step 2 — Deploy Kali Linux (Attacker VM)
- Import prebuilt OVA image
- Assign: 2 CPUs, 3–4 GB RAM
- Network Adapter 1 → NAT
- Network Adapter 2 → Host-Only

```bash
# Update system after boot
sudo apt update && sudo apt upgrade -y

# Create lab folder structure
mkdir -p ~/lab/{scans,notes,pcaps,screenshots}
```

### Step 3 — Deploy OWASP Juice Shop (Target)
```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker pull bkimminich/juice-shop
sudo docker run -d -p 3000:3000 --name juice bkimminich/juice-shop
```

### Step 4 — Verify Connectivity
```bash
# Discover hosts on Host-Only network
nmap -sn 192.168.56.0/24
```

### Step 5 — Basic Validation
```bash
# Service scan on target
nmap -sV -p- <target-ip> -oN ~/lab/scans/initial_scan.txt
```
- ✅ Accessed Juice Shop at `http://<target-ip>:3000`
- ✅ Intercepted traffic using Burp Suite
- ✅ Captured packets in Wireshark

---

## 📁 Evidence Collected

- [x] VM list screenshot
- [x] IP configuration (`ip a` output)
- [x] Successful ping — Kali → Target
- [x] Nmap scan output
- [x] Juice Shop accessible in browser
- [x] Burp Suite intercepted request
- [x] Wireshark packet capture
- [x] Lab Build PDF Report

---

## 📚 Skills Learned

- ✅ Setting up virtualized environments for pentesting
- ✅ Network segmentation (NAT vs Host-Only)
- ✅ Deploying intentionally vulnerable applications
- ✅ Basic usage of Nmap, Burp Suite, and Wireshark
- ✅ Lab isolation — keeping test traffic off the real network

---

## 🔗 Resources

- [VirtualBox Setup](https://youtu.be/w-1B_Y6KJ-U)
- [Kali Linux Install](https://youtu.be/GeyZ4A1TgOE)
- [OWASP Juice Shop](https://youtu.be/2cB5XNhAovA)
- [DVWA Setup](https://youtu.be/NPqerU5WqfM)
- [Burp Suite Docs](https://portswigger.net/burp/documentation/desktop)
- [Wireshark Docs](https://www.wireshark.org/docs/)

---

## ⚠️ Disclaimer

> This lab is built **strictly for educational purposes** in an isolated environment.  
> All testing is performed only on intentionally vulnerable applications.  
> No real systems were targeted or harmed.

---

*Part of my Ethical Hacking & Cybersecurity Internship at **Maincrafts Technology***
