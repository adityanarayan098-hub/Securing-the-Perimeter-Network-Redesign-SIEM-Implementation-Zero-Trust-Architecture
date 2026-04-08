# 🔐 Securing the Perimeter: Network Redesign, SIEM & Zero Trust Implementation

## 📌 Overview
This project focuses on securing the network infrastructure of a cryptocurrency exchange that suffered a major breach due to weak perimeter security.

The objective was to identify vulnerabilities, redesign a secure network architecture, implement SIEM monitoring, and apply Zero Trust principles to prevent future attacks.

---

## 🚨 Problem Statement
The organization faced:
- Lack of network segmentation  
- Weak firewall configurations  
- No DMZ for public-facing servers  
- Poor visibility into network activity  

This resulted in a major breach where internal servers were compromised and cryptocurrency assets were stolen.

---

## 🛡️ Key Implementations

### 🔹 1. Network Security Redesign
- Implemented **Network Segmentation**
- Created **Public-DMZ & Private-DMZ**
- Isolated internal resources from public-facing servers
- Secured file server access using **VPN**

---

### 🔹 2. Firewall & Access Control
- Configured firewalls to filter incoming/outgoing traffic  
- Restricted unauthorized access  
- Reduced attack surface  

---

### 🔹 3. SIEM Implementation (ELK Stack)
- Deployed **ELK Server (Elasticsearch, Logstash, Kibana)**  
- Configured **Filebeat** for log forwarding  
- Enabled:
  - 📊 Centralized logging  
  - ⚡ Real-time alerting  
  - 🔍 Forensic analysis  

---

### 🔹 4. Continuous Monitoring
- Monitored web server activity in real-time  
- Visualized logs using Kibana dashboards  
- Detected anomalies and suspicious behavior  

---

### 🔹 5. Zero Trust Architecture
Implemented key principles:
- 🔄 Continuous Monitoring  
- 🔐 Encrypted Communication  
- ⏳ Per-session Access  

✔ Selected Model: **Enclave Gateway**
- Created secure micro-segmentation  
- Prevented lateral movement  
- Improved visibility across systems  

---

## 🛠️ Tools & Technologies
- VirtualBox  
- ELK Stack (Elasticsearch, Logstash, Kibana)  
- Filebeat  
- Networking Concepts (TCP/IP, Subnets)  
- VPN (Secure Communication)  

---

## 📊 Project Workflow
1. Identify vulnerabilities  
2. Redesign secure network architecture  
3. Implement firewall & segmentation  
4. Deploy SIEM system  
5. Enable monitoring & logging  
6. Apply Zero Trust principles  

---

## 📚 Key Learnings
- Real-world network security design  
- Importance of segmentation & DMZ  
- Hands-on SIEM implementation  
- Threat detection & monitoring  
- Zero Trust vs Traditional Security  

---

## 🎯 Future Improvements
- Automate threat detection using AI/ML  
- Integrate IDS/IPS systems  
- Enhance alerting mechanisms  
- Deploy in cloud (AWS/Azure)  

---

## 📸 Screenshots
- Network Architecture Diagram  
- VirtualBox Setup  
- ELK Dashboard  
- Filebeat Logs  

(Add your screenshots here)

---

## ⚠️ Disclaimer
This project is created for educational purposes only.  
All security practices demonstrated should be used ethically.

---

## 📬 Contact
- GitHub: Aditya Narayan  
- LinkedIn: https://www.linkedin.com/in/adityanarayan2990/  
