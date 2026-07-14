# FortiGate Network Security Lab

### 🚀 Project Overview
This project involves setting up a comprehensive laboratory environment to simulate an enterprise network, featuring a **FortiGate Next-Generation Firewall (NGFW)** to secure internal infrastructure. The objective is to apply real-world network security concepts, including Access Control, traffic inspection, and threat detection.

### 🌐 Network Topology
* **Attacker:** Kali Linux VM (used for reconnaissance and scanning simulations).
* **Target:** Windows 10 VM.
* **Security Device:** FortiGate VM Firewall.

---

### 🛡️ Finalized Firewall Policy Configuration
The following configuration demonstrates the finalized firewall policies, organized and hardened with active Security Profiles to ensure comprehensive network protection:

<img width="1915" height="581" alt="Finalized Firewall Policy Configuration" src="https://github.com/user-attachments/assets/a0838c5a-5cd0-42de-8bed-dd65d4ac4ab6" />

---

### 🔍 Detection of Reconnaissance Activity
To validate the security posture, an internal network reconnaissance simulation was conducted using `Nmap` from the Kali Linux instance. The firewall successfully monitored and logged the traffic, confirming its capability to detect suspicious activity in real-time:

<img width="1023" height="422" alt="Detecting Reconnaissance Activity via FortiGate Traffic Logs" src="https://github.com/user-attachments/assets/3ada054b-48a0-42f7-9c3d-c99e0670a84f" />

---

### 🛠️ Key Skills Applied
* **Firewall Engineering:** Professional-grade configuration of Firewall Policies and Network Address Translation (NAT).
* **Threat Defense:** Implementation of advanced Security Profiles, including Intrusion Prevention Systems (IPS) and Application Control, to safeguard sensitive assets.
* **Security Monitoring:** Practical application of SOC Analyst workflows through traffic log analysis to identify and investigate malicious network behavior.
