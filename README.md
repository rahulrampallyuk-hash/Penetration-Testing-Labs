# Penetration Testing Laboratory
**MSc Cyber Security - Ethical Hacking Module (LD7010)**  
*Northumbria University, London Campus | September 2025 - January 2026*

---

## 📋 Project Overview

This repository documents my hands-on penetration testing work conducted as part of the Ethical Hacking module (LD7010) for my MSc in Cyber Security. The project involved designing a virtual penetration testing environment, executing various attack scenarios, and implementing defensive countermeasures.

**Objective:** Demonstrate understanding of offensive security techniques and defensive security measures through practical application.

---

## 🛠️ Lab Environment

### **Setup:**
- **Virtualization Platform:** UTM (macOS)
- **Attacker Machine:** Kali Linux
- **Target Machine:** Debian 11 (with SSH and FTP services configured)
- **Network:** Isolated virtual network for controlled testing

### **Tools Used:**
- **Kali Linux** - Penetration testing distribution
- **Nmap** - Network reconnaissance and port scanning
- **Hydra** - Password cracking and brute-force tool
- **fail2ban** - Intrusion prevention system

---

## 🎯 Attack Scenarios Executed

### **1. SSH Brute Force Attack**

**Objective:** Test SSH service security against brute-force attacks

**Methodology:**
1. Network reconnaissance using Nmap to identify SSH service
2. Dictionary attack using Hydra with common password lists
3. Analysis of authentication mechanisms
4. Documentation of successful exploitation

**Key Commands:**
```bash
# Nmap scan to identify SSH service
nmap -sV -p 22 [target-ip]

# Hydra brute-force attack
hydra -l [username] -P wordlist.txt ssh://[target-ip]
```

**Results:**
- Successfully identified SSH service running on port 22
- Demonstrated vulnerability to weak password configurations
- Gained unauthorized access using common passwords
- Documented time-to-compromise metrics

**Key Findings:**
- Weak passwords can be cracked in minutes
- Default configurations are often vulnerable
- Rate limiting is essential for SSH services

---

### **2. FTP Service Exploitation**

**Objective:** Assess FTP service security and configuration vulnerabilities

**Methodology:**
1. Service enumeration using Nmap
2. Testing for anonymous FTP access
3. Brute-force attack on FTP credentials using Hydra
4. File system reconnaissance

**Key Commands:**
```bash
# Nmap FTP service scan
nmap -sV -p 21 [target-ip]

# Test anonymous FTP access
ftp [target-ip]

# Hydra FTP brute-force
hydra -l [username] -P wordlist.txt ftp://[target-ip]
```

**Results:**
- Identified FTP service configuration issues
- Found anonymous access enabled (common misconfiguration)
- Successfully exploited weak authentication
- Accessed sensitive file directories

---

### **3. Network Reconnaissance**

**Objective:** Comprehensive network mapping and service enumeration

**Methodology:**
1. Host discovery
2. Port scanning
3. Service version detection
4. Operating system fingerprinting

**Key Commands:**
```bash
# Comprehensive Nmap scan
nmap -sS -sV -O -A [target-ip]

# Detailed service enumeration
nmap -sC -sV -p- [target-ip]
```

**Results:**
- Mapped complete network topology
- Identified all running services and versions
- Detected potential vulnerabilities in service configurations
- Created detailed reconnaissance report

---

## 🛡️ Defensive Countermeasures Implemented

### **fail2ban Configuration**

**Purpose:** Prevent brute-force attacks by banning IPs after failed login attempts

**Implementation:**
- Installed and configured fail2ban on target system
- Set up SSH jail to monitor authentication logs
- Configured ban policies (3 failed attempts = 10 minute ban)
- Tested effectiveness against brute-force attacks

**Results:**
- Successfully blocked brute-force attempts after 3 failed logins
- Reduced attack surface significantly
- Demonstrated effective defensive security practices

### **Additional Security Hardening:**
- Changed default SSH port
- Disabled root login via SSH
- Implemented key-based authentication
- Configured FTP to disable anonymous access
- Applied principle of least privilege

---

## 📊 Key Learnings

### **Technical Skills Developed:**
- Proficiency with penetration testing tools (Nmap, Hydra)
- Understanding of network protocols (SSH, FTP)
- Linux system administration and hardening
- Security configuration best practices
- Vulnerability assessment methodology

### **Security Principles:**
- **Defense-in-depth** - Multiple layers of security controls
- **Red team/Blue team thinking** - Understanding both attack and defense
- **Risk assessment** - Evaluating vulnerability severity and impact
- **Documentation** - Proper reporting is critical for professional work

### **Professional Practice:**
- Following ethical hacking guidelines
- Documenting findings systematically
- Communicating technical details clearly
- Balancing security with usability

---

## 📝 Reporting and Documentation

All findings were documented following industry-standard penetration testing report format:
- Executive summary
- Technical methodology
- Detailed findings with severity ratings
- Evidence (screenshots and logs)
- Remediation recommendations
- Risk assessment

---

## ⚖️ Ethical Considerations

All penetration testing activities were:
- ✅ Conducted in controlled, isolated lab environment
- ✅ Performed on systems I owned/had permission to test
- ✅ Documented for educational purposes only
- ✅ Following responsible disclosure practices
- ✅ Compliant with Computer Misuse Act 1990 (UK law)

---

## 🎓 Academic Context

**Module:** LD7010 - Ethical Hacking  
**Institution:** Northumbria University, London Campus  
**Programme:** MSc Cyber Security with Advanced Practice  
**Duration:** September 2025 - January 2026  
**Assessment:** Technical report + Practical demonstration

---

## 📬 Contact

**Rahul Rampally**  
MSc Cyber Security Student  
📧 rahul.rampally.uk@gmail.com  
💼 [LinkedIn](https://www.linkedin.com/in/rahulrampallycyber)  

---

## ⚠️ Disclaimer

This repository is for educational purposes only. All testing was conducted in a controlled lab environment on systems I had explicit permission to test. This work demonstrates security research methodology and should not be used for unauthorized access to any systems.
