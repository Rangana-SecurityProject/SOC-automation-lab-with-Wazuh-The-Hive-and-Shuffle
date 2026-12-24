# SOC automation lab with Wazuh, The Hive and Shuffle 


## 1. Project Overview
**Project Introduction**

This project focuses on designing and implementing an **automated Security Operations Center (SOC) lab** using **Wazuh SIEM, TheHive, and Shuffle SOAR** to simulate real-world cybersecurity monitoring, threat detection, incident investigation, and automated response.

The lab demonstrates how security technologies can be integrated to collect and analyze security logs, identify suspicious activities, automate incident response workflows, and manage security incidents efficiently.

**Wazuh** serves as the central SIEM platform for security event collection, monitoring, and threat detection. **Shuffle SOAR** automates security workflows, including alert enrichment, incident creation, and response actions. **TheHive** provides a centralized platform for incident investigation, case management, and tracking security incidents throughout their lifecycle.

The project aims to demonstrate practical SOC operations by integrating these technologies into an end-to-end security monitoring and incident response environment.


**Project Objectives**
**Scope of the SOC Automation Lab**
**Technologies and Tools Used**


## 2. SOC Lab Infrastructure Design
**SOC Automation Architecture**
**Infrastructure Network Diagram**

<img width="1119" height="644" alt="diagram (1)" src="https://github.com/user-attachments/assets/4957f72a-c3bb-46b0-830e-87cee5be80f9" />

**Virtual Machine Configuration**

- Created and configured a **Windows Virtual Machine** using **Oracle VirtualBox** to establish a controlled cybersecurity testing environment.
- Downloaded and installed **Microsoft Sysmon (System Monitor)** to capture detailed Windows system activities and security-related events.
- Downloaded and applied **Sysmon configuration files** to enhance event logging and monitor suspicious activities, including process creation, network connections, and other security-relevant events.
- Prepared the virtual machine for **security monitoring, log analysis, and threat detection** as part of the SOC lab environment.

<img width="1707" height="958" alt="image" src="https://github.com/user-attachments/assets/028abeeb-2795-4c26-a62e-f343f7dc2f18" />

<img width="1684" height="952" alt="image" src="https://github.com/user-attachments/assets/eaf9851a-1336-4f7f-8179-9ef83dbb1457" />

<img width="1692" height="948" alt="image" src="https://github.com/user-attachments/assets/d11774b4-91f8-4ce0-b23d-8a22adf09e0d" />



**Network Configuration and IP Addressing**
**Hardware and Software Requirements**


## 3. Wazuh SIEM Deployment and Configuration


**Wazuh Server Deployment in Google Cloud**

To establish a centralized security monitoring environment, I utilized **Google Cloud Platform (GCP)** to deploy a **Wazuh SIEM server** on a Linux-based virtual machine using Google Compute Engine with 4CPUs and 16GB RAM. This server is designed to collect, analyze, and monitor security events from connected endpoints, enabling real-time threat detection, log analysis, and security incident investigation.

The deployment provides the foundation for integrating **Wazuh, TheHive, and Shuffle** to build an automated Security Operations Center (SOC) environment.

<img width="1908" height="755" alt="image" src="https://github.com/user-attachments/assets/b81c7620-fb89-4ff5-a88a-2c3e7d28c392" />

(Google cloud CLI installed and SSH key configured to access servers from host machine)

<img width="1898" height="626" alt="image" src="https://github.com/user-attachments/assets/39462a37-1b8d-4b4c-8f14-b4de393015b3" />


Enable HTTPS traffic from the server firewall for web interface access to the Wazuh server.

<img width="1912" height="879" alt="image" src="https://github.com/user-attachments/assets/5209211a-35d6-40c8-8aa1-966903969214" />



**Wazuh Indexer and Dashboard Configuration**
**Windows and Linux Agent Deployment**
**Security Log Collection and Monitoring**
**Custom Detection Rules and Alert Configuration**

/////////////////////////////////////////
## 4. Threat Detection and Security Monitoring
**Brute-Force Attack Detection**
**Suspicious PowerShell Activity Detection**
**Unauthorized Access Detection**
**File Integrity Monitoring (FIM)**
**Privilege Escalation Detection**
**Suspicious Network Activity Monitoring**

/////////////////////////////////////////


## 5. TheHive Incident Management Integration
**TheHive Installation and Configuration**


Configured a cloud-based Linux virtual machine using **Google Cloud Compute Engine** to host **TheHive**, a security incident response platform. The environment is designed to support centralized incident management, alert investigation, case tracking, and automated incident response through integration with **Wazuh SIEM and Shuffle SOAR**.

<img width="1911" height="761" alt="image" src="https://github.com/user-attachments/assets/f7688240-db5e-47c7-8f2b-e58b515b8f0a" />


**Organization and User Management**
**API Integration with Shuffle**
**Automated Security Alert Creation**
**Incident Classification and Prioritization**
**Security Case Management and Investigation**


## 6. Shuffle SOAR Deployment and Configuration
**Shuffle SOAR Installation**
**Webhook Configuration**
**Wazuh and Shuffle Integration**
**TheHive and Shuffle API Integration**
**Automated Workflow Development**
**Security Alert Enrichment**


## 7. SOC Automation Playbook Development
**Automated Brute-Force Attack Response**
**Suspicious IP Address Reputation Verification**
**Automated Incident Creation in TheHive**
**Threat Intelligence Enrichment**
**Automated Email Notifications**
**Automated IP Blocking**
**Incident Escalation and Response Workflows**


## 8. End-to-End SOC Automation Workflow
**Security Event Generation**
**Log Collection Through Wazuh Agents**
**Threat Detection and Alert Generation**
**Alert Forwarding to Shuffle**
**Automated Threat Intelligence Enrichment**
**TheHive Incident Creation**
**Automated Response and Analyst Investigation**
**Incident Resolution and Case Closure**

## 9. Attack Simulation and Validation
**Brute-Force Attack Simulation**
**Failed Login Attempt Testing**
**Suspicious PowerShell Execution Testing**
**File Integrity Modification Testing**
**Alert Detection and Response Validation**
**Automation Playbook Testing**


## 10. SOC Monitoring and Incident Investigation
**Wazuh Security Dashboard Analysis**
**Security Alert Investigation**
**Threat Intelligence Analysis**
**Incident Timeline Reconstruction**
**MITRE ATT&CK Technique Mapping**
**Incident Documentation**




## 11. Challenges Encountered and Troubleshooting

During the deployment of the **SOC Automation Lab using Wazuh SIEM, TheHive, and Google Cloud Platform (GCP)**, I encountered several technical challenges related to cloud infrastructure, SSH authentication, network security, package dependencies, and Java runtime compatibility.

 **1. SSH Authentication Issues (Google Cloud)**

- **Problem:** Encountered `Permission denied (publickey)` errors when attempting to connect to the cloud-hosted Linux virtual machines using Windows PowerShell.
- **Root Cause:** Google Cloud OS Login was enabled, requiring SSH key authentication associated with the authorized Google account.
- **Solution:** Installed and configured the Google Cloud CLI to establish authenticated SSH connections. Additionally, resolved a Windows PowerShell execution-policy restriction by using `gcloud.cmd` instead of `gcloud.ps1`.
- **Outcome:** Successfully established secure SSH connectivity from Windows PowerShell to the Google Cloud virtual machine.

 **2. Wazuh Dashboard Connectivity and HTTPS Configuration**

- **Challenge:** Configuring network access to the Wazuh Dashboard hosted on Google Cloud.
- **Troubleshooting:** Reviewed Google Cloud firewall settings, HTTPS traffic permissions, and the required TCP port `443`.
- **Solution:** Configured HTTPS access settings and verified the Wazuh Dashboard endpoint.
- **Outcome:** Successfully accessed the Wazuh Dashboard through the cloud-hosted server.

 **3. TheHive Package Dependency Issues**

- **Problem:** Encountered an `Unable to locate package` error while installing TheHive dependencies on Debian 13 (Trixie).
- **Root Cause:** The required package was unavailable through the configured Debian package repositories.
- **Solution:** Updated the package repositories and installed the remaining dependencies without the unavailable package.
- **Outcome:** Successfully installed the required initial dependencies for TheHive.

 **4. Java Installation and Repository Compatibility**

- **Problem:** Java was not installed, and Java 11 and Java 17 packages were unavailable through the default Debian repositories.
- **Root Cause:** The configured repositories did not provide the required Java versions.
- **Solution:** Added the Amazon Corretto repository and installed both Java 11 and Java 17.
- **Outcome:** Successfully installed the Java runtimes required for the planned Apache Cassandra and TheHive deployment.

**5. Java Runtime Version Configuration**

- **Problem:** The system automatically selected Java 17 as the default runtime, while Apache Cassandra 4.1 required Java 11.
- **Troubleshooting:** Used `java -version` and `update-alternatives --config java` to identify the installed Java versions and default runtime.
- **Solution:** Identified the required configuration to set Java 11 as the system default while retaining Java 17 for TheHive.
- **Status:** Java installation completed successfully; final runtime configuration verification remains pending.

---

**Key Technical Skills Demonstrated**

- **Cloud Infrastructure:** Google Cloud Compute Engine and Linux virtual machine administration.
- **Network Security:** Firewall configuration, HTTPS connectivity, and SSH authentication.
- **Linux Administration:** Debian package management, repository configuration, and dependency troubleshooting.
- **Java Runtime Management:** Installing and managing multiple Java versions using Amazon Corretto.
- **Security Monitoring:** Wazuh SIEM deployment and dashboard connectivity.
- **Incident Response Infrastructure:** Preparing TheHive for centralized security incident management.
- **Problem-Solving:** Diagnosing configuration errors and implementing practical troubleshooting solutions.



## 12. Project Conclusion
Project Achievements
Technical Skills Demonstrated
Security Automation Benefits
Future Improvements
