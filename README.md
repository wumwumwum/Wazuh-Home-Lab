# Wazuh Home-Lab

## ℹ️Intro and Overview

In an effort to better understand threat detection, integrity monitoring, and incident response, I completed this forked project, setting up a Wazuh home lab environment. This helped me learn more about a SOC analysts toolset and gain hands-on experience in security monitoring, alerting, and response. 

This was a project that was designed and shared by [0xrajneesh](https://github.com/0xrajneesh/Wazuh-Home-Lab/).
It was an excellent tutorial and was an invaluable resource in the design and implementation of my test environment.
Please, click through to [0xrajneesh Wazuh Home-Lab repo](https://github.com/0xrajneesh/Wazuh-Home-Lab/) to explore his work.


![Blue Sand White Beach Simple Watercolor Etsy Shop Banner (7)](https://github.com/0xrajneesh/Wazuh-Home-Lab/assets/40385860/651c105c-0f5b-4eda-ac51-3b52e33b2374)

## 🧮My Lab Description

- **Hardware**:
  - Proxmox server
  - Laptop to SSH from
- **VM/ISO Image**:
  - Wazuh OVA Image
  - Windows 10 Machine OVA image
  - Ubuntu Server 22.04 Image
  - Kali Linux(Attacker Machine) OVA image

## 🖼️Lab Diagram

![Home-Lab (4)](https://github.com/0xrajneesh/Home-Lab/assets/40385860/a9d12473-c560-45b5-be95-e6d4dad597ec)


## </> What I learned?
I gained hands-on experience in:

-  **Setup and Implementation of Wazuh**: Wazuh installation, setup, usage, and troubleshooting. 
-  **Failed SSH Logins**: Detects repeated failed SSH login attempts within a short time frame, indicative of brute force attacks.  
-  **Unauthorized Access to Sensitive Files**: Alerts when unauthorized access is detected on files containing sensitive data or system configuration.  
-  **Executable File Modification**: Monitors changes to executable files and alerts on modifications, which could indicate malicious activity.  
-  **Anomalous Network Traffic**: Detects unusual patterns in network traffic such as large data transfers or unexpected protocols.  
-  **User Account Creation**: Notifies when a new user account is created on the system, which could be indicative of unauthorized access.  
-  **Abnormal Process Execution**: Alerts on the execution of uncommon or suspicious processes, potentially signaling malware activity.  
-  **Privilege Escalation Attempts**: Flags attempts to escalate user privileges, which may indicate an attempted compromise.
-  **Unusual Registry Modifications**: Monitors changes to the Windows registry and alerts on suspicious modifications, often associated with malware.
-  **Outbound Traffic to Known Malicious IPs**: Alerts when network traffic is observed to destinations with a history of malicious activity.
-  **Critical Service Stopped**: Notifies when critical system services are stopped unexpectedly, potentially indicating a disruption or compromise.
-  **Suspicious PowerShell Commands**: Alerts on the execution of suspicious PowerShell commands, often used by attackers for reconnaissance or exploitation.
-  **Unusual Account Activity**: Detects abnormal account activity such as multiple failed login attempts or login from unusual locations.
-  **Security Policy Violations**: Notifies when security policies, such as firewall rules or access controls, are violated, indicating potential security breaches. 


## 🧑‍💻Notes
  - This project was meant to fill a knowledge gap, having been exposed to Splunk but not Wazuh
  - I found the installation and implementation of Wazuh to be a cleaner process
  - Wazuh feels and functions like it was made for users while Splunk feels like it looks impressive to C-Suite [Infographic](https://github.com/wumwumwum/Wazuh-Home-Lab/blob/main/images/WAZUHvsSPLUNK.jpg?raw=true)
  - I found this really clean, concise [Infographic](https://github.com/wumwumwum/Wazuh-Home-Lab/blob/main/images/infographic.jpg?raw=true) detailing the differences between Wazuh and Splunk (credit: tayyab-shahzad-cyber)
 


