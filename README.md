# SOC automation lab with Wazuh, The Hive and Shuffle 


## 1. Project Overview
**Project Introduction**

This project focuses on designing and implementing an **automated Security Operations Center (SOC) lab** using **Wazuh SIEM, TheHive, and Shuffle SOAR** to simulate real-world cybersecurity monitoring, threat detection, incident investigation, and automated response.

The lab demonstrates how security technologies can be integrated to collect and analyze security logs, identify suspicious activities, automate incident response workflows, and manage security incidents efficiently.

**Wazuh** serves as the central SIEM platform for security event collection, monitoring, and threat detection. **Shuffle SOAR** automates security workflows, including alert enrichment, incident creation, and response actions. **TheHive** provides a centralized platform for incident investigation, case management, and tracking security incidents throughout their lifecycle.

The project aims to demonstrate practical SOC operations by integrating these technologies into an end-to-end security monitoring and incident response environment.

## 2. SOC Lab Infrastructure Design

### 2.1 Google Cloud Infrastructure Security

Security was considered during the deployment of Wazuh, TheHive, and Shuffle. Each platform was hosted on a separate Google Cloud virtual machine, providing infrastructure separation and allowing network access to be managed independently.

**Dedicated Virtual Machines**

The SOC architecture consists of three separate servers:

- **Wazuh Server:** Security monitoring, log collection, and threat detection.
- **TheHive Server:** Security alert investigation and incident response management.
- **Shuffle Server:** Security workflow orchestration and automation.

This separation improves infrastructure organization and allows security controls to be applied to individual services.

<img width="1909" height="802" alt="image" src="https://github.com/user-attachments/assets/5720b755-f2ea-4c40-a2be-813ed0f1a2b3" />


### 2.2 Static External IP Configuration

- Provides consistent dashboard access.
- Reduces connectivity problems after VM restarts.
- Simplifies firewall and integration configuration.
- Supports reliable communication between security platforms.

### 2.3 Google Cloud Firewall Configuration

Dedicated ingress firewall rules were configured for the three security dashboards.

| Firewall Rule | Target Server | Protocol | Port |
|---|---|---|---|
| allow-wazuh-dashboard | Wazuh | TCP | 443 |
| allow-thehive-dashboard | TheHive | TCP | 443 |
| allow-shuffle-dashboard | Shuffle | TCP | 3443 |

These rules allow access to the required web interfaces without relying on a single unrestricted dashboard rule.

### Source IP Restriction

The Shuffle dashboard firewall rule was configured with a specific trusted source IP address with /32 subnet rather than unrestricted access from the internet.

This limits dashboard access to traffic originating from the approved address.

**Security benefits:**

- Reduces unnecessary public exposure.
- Limits access to authorized network locations.
- Supports a least-privilege network security approach.
- Reduces the attack surface of the SOAR environment.


### 2.4 Containerized Service Deployment

TheHive and Shuffle were deployed using Docker-based environments.

Containerization provides several operational advantages:

- Separates application services into individual containers.
- Simplifies application deployment and management.
- Supports service-level troubleshooting.
- Enables consistent application configuration.
- Improves deployment reproducibility.


### 2.5 TheHive Reverse Proxy Configuration

TheHive was configured to use Nginx as a reverse proxy.

Nginx routes incoming HTTPS requests to the appropriate internal application services.

The deployment includes:

- TheHive application
- Cortex
- Cassandra
- Elasticsearch
- Nginx reverse proxy

The reverse proxy provides a centralized HTTPS entry point while allowing application services to communicate using Docker's internal networking.

This architecture supports more controlled access to backend services.



**Recommended Security Enhancements**

The following controls are identified as future improvements and should not be considered fully implemented until verified.

**Network Hardening**

- Restrict all dashboard firewall rules to trusted source IP ranges.
- Review existing default firewall rules.
- Block unnecessary public access to OpenSearch and application backend ports.
- Restrict SSH access to authorized administrators.
- Use private networking for service-to-service communication wherever practical.

**Identity and Access Management**

- Replace default application credentials.
- Implement strong, unique passwords.
- Enable multifactor authentication where supported.
- Apply role-based access control.
- Restrict administrative privileges.

**Container Security**

- Regularly update Docker images.
- Scan container images for vulnerabilities.
- Avoid unnecessary privileged containers.
- Secure environment files containing API keys and credentials.
- Monitor container health and resource consumption.

**Monitoring and Incident Response**

- Enable appropriate Google Cloud audit logging.
- Monitor authentication failures and suspicious activity.
- Integrate Wazuh alerts with Shuffle workflows.
- Configure automated incident creation in TheHive.
- Validate alert delivery and incident response workflows.

---


<img width="1119" height="644" alt="diagram (1)" src="https://github.com/user-attachments/assets/4957f72a-c3bb-46b0-830e-87cee5be80f9" />

**Virtual Machine Configuration**

- Created and configured a **Windows Virtual Machine** using **Oracle VirtualBox** to establish a controlled cybersecurity testing environment.
- Downloaded and installed **Microsoft Sysmon (System Monitor)** to capture detailed Windows system activities and security-related events.
- Downloaded and applied **Sysmon configuration files** to enhance event logging and monitor suspicious activities, including process creation, network connections, and other security-relevant events.
- Prepared the virtual machine for **security monitoring, log analysis, and threat detection** as part of the SOC lab environment.

<img width="1707" height="958" alt="image" src="https://github.com/user-attachments/assets/028abeeb-2795-4c26-a62e-f343f7dc2f18" />

<img width="1684" height="952" alt="image" src="https://github.com/user-attachments/assets/eaf9851a-1336-4f7f-8179-9ef83dbb1457" />

<img width="1692" height="948" alt="image" src="https://github.com/user-attachments/assets/d11774b4-91f8-4ce0-b23d-8a22adf09e0d" />



## 3. Wazuh SIEM Deployment and Configuration


**Wazuh Server Deployment in Google Cloud**

To establish a centralized security monitoring environment, I utilized **Google Cloud Platform (GCP)** to deploy a **Wazuh SIEM server** on a Linux-based virtual machine using Google Compute Engine with 4CPUs and 16GB RAM. This server is designed to collect, analyze, and monitor security events from connected endpoints, enabling real-time threat detection, log analysis, and security incident investigation.

**Installation**

sudo apt update

sudo apt upgrade -y

sudo apt install -y curl wget

curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh

sudo bash ./wazuh-install-5.0.0.sh -a -id

sudo systemctl status wazuh-manager

sudo systemctl status wazuh-indexer

sudo systemctl status wazuh-dashboard

sudo systemctl status filebeat

sudo systemctl enable wazuh-manager

sudo systemctl enable wazuh-indexer

sudo systemctl enable wazuh-dashboard

sudo systemctl enable filebeat

sudo systemctl restart wazuh-manager

sudo systemctl restart wazuh-indexer

sudo systemctl restart wazuh-dashboard

sudo systemctl restart filebeat

<img width="1894" height="877" alt="image" src="https://github.com/user-attachments/assets/2cb2032b-89bd-4bab-a239-c70f024052eb" />



## 4. TheHive Incident Management Integration


Configured a cloud-based Linux virtual machine using **Google Cloud Compute Engine** to host **TheHive**, a security incident response platform. The environment is designed to support centralized incident management, alert investigation, case tracking, and automated incident response through integration with **Wazuh SIEM and Shuffle SOAR**.

The setup included:

TheHive 6
Cortex
Cassandra
Elasticsearch
Nginx reverse proxy
TheHive Flow

### Installation

sudo apt update

sudo apt upgrade -y

**Docker prerequisites** 

sudo apt install -y ca-certificates curl gnupg git

**Install Docker Engine and Docker Compose**

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg \ -o /etc/apt/keyrings/docker.asc


sudo chmod a+r /etc/apt/keyrings/docker.asc

. /etc/os-release

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian ${VERSION_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null


sudo apt update

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker

sudo docker --version

sudo docker compose version

sudo usermod -aG docker "$USER"

**Start TheHive Docker containers**

docker compose up -d

docker compose ps

docker compose logs --tail=100 thehive

docker compose logs --tail=100 cassandra

docker compose logs --tail=100 elasticsearch

docker compose logs --tail=100 nginx

curl -i http://localhost:9000/thehive

curl -i http://localhost:9001/cortex

docker exec nginx nginx -T


<img width="1920" height="880" alt="image" src="https://github.com/user-attachments/assets/0f911dfb-6f22-4a71-9e08-dd377794d61f" />


## 5. Shuffle SOAR Deployment and Configuration

Shuffle is an open-source Security Orchestration, Automation, and Response (SOAR) platform designed to automate security operations by integrating multiple security tools into centralized workflows.

In this project, Shuffle serves as the automation component connecting Wazuh SIEM and TheHive incident response platform and the Shuffle environment was deployed on a dedicated Google Cloud Compute Engine virtual machine.

The objective is to automate security alert processing, reduce manual investigation efforts, and improve incident response efficiency.

| Component | Requirement |
|---|---|
| Cloud Provider | Google Cloud Platform (GCP) |
| Infrastructure | Compute Engine Virtual Machine |
| Operating System | Linux |
| Containerization | Docker and Docker Compose |
| SOAR Platform | Shuffle |
| Database/Search Engine | OpenSearch |
| Network | Google Cloud VPC |
| Dashboard Protocol | HTTPS |
| Dashboard Port | TCP 3443 |
| Backend Service Port | TCP 5001 |
| Container Management | Docker CLI |


**Installation**

sudo apt update

sudo apt upgrade -y

sudo apt install -y curl git ca-certificates gnupg


sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/debian/gpg \ -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc

. /etc/os-release 

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian ${VERSION_CODENAME} stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update

sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

sudo systemctl enable --now docker

sudo docker --version

sudo docker compose version

**Download Shuffle**

git clone https://github.com/Shuffle/Shuffle.git

cd Shuffle

find . -name "docker-compose*.yml" -o -name "docker-compose*.yaml"

sudo docker compose up -d

sudo docker ps

curl -k -I https://localhost:3443

sudo docker restart shuffle-frontend

sudo docker restart shuffle-backend

sudo docker restart shuffle-orborus


<img width="1913" height="887" alt="image" src="https://github.com/user-attachments/assets/ec6d91ea-df9a-4cb2-97e7-ebc25f0af0a3" />


**Wazuh to Shuffle SOAR Integration**

**Objective:** Establish automated security alert forwarding between Wazuh SIEM and Shuffle SOAR to support faster threat detection, investigation, and incident response.

**Implementation Steps:**

- **Webhook Configuration:** Created a webhook trigger in Shuffle to receive security alerts from Wazuh.
- **Private Network Communication:** Configured communication between Wazuh and Shuffle using Google Cloud internal IP addresses.
- **Connectivity Testing:** Successfully transmitted simulated Wazuh security alerts to Shuffle using HTTP POST requests.
- **Workflow Troubleshooting:** Resolved Shuffle Orborus connectivity issues by configuring internal Docker networking.
- **Execution Verification:** Confirmed successful webhook execution and validated the received JSON alert data.
- **Automatic Alert Forwarding (Pending):** Configure Wazuh's built-in Shuffle integration to automatically forward security alerts.
- **Incident Automation (Planned):** Integrate Shuffle with TheHive to automate alert enrichment, incident creation, and SOC analyst notifications.

wha<img width="1893" height="753" alt="image" src="https://github.com/user-attachments/assets/5fa9f438-03b4-4561-94b5-8fafc67c850b" />

**Generate manual alert for testing**

<img width="1894" height="881" alt="image" src="https://github.com/user-attachments/assets/b4c605ab-8130-4181-bf06-72f36ad7b778" />

**Enable real-time File Integrity Monitoring for automation**

<directories realtime="yes">/var/ossec/soc-fim-lab</directories>

<img width="1886" height="860" alt="image" src="https://github.com/user-attachments/assets/b3d31039-4ba8-4f31-b5af-54342b945fe0" />

## 6. Windows Agent Deployment and Security Telemetry Collection

The Windows 10 VirtualBox endpoint was integrated with the Wazuh SIEM to support centralized security monitoring, endpoint visibility, and incident investigation.

<img width="1920" height="650" alt="image" src="https://github.com/user-attachments/assets/2c4d5da0-9416-4710-95f3-99b51dd67bc7" />


**Completed configuration:**
- Installed and enrolled the Windows Wazuh agent.
- Established secure, source-restricted network connectivity to the Wazuh Manager hosted on Google Cloud.
- Verified the agent's Active status in the Wazuh Dashboard.
- Confirmed Sysmon64 was running.
- Configured Wazuh to monitor the `Microsoft-Windows-Sysmon/Operational` event channel.

**Planned telemetry generation and investigation:**
1. Process creation and execution monitoring.
2. Network connection monitoring.
3. File creation monitoring.
4. Windows Registry modification monitoring.
5. DNS query monitoring.
6. Process access monitoring.
7. PowerShell execution monitoring.
8. Successful authentication monitoring.
9. Failed authentication monitoring.
10. User account creation monitoring.

**Objective:** Generate controlled Windows security events, verify their collection in Wazuh, investigate relevant activity, and evaluate automated alert handling through Shuffle SOAR and TheHive.


**1. Process creation and execution monitoring. Sysmon Event ID 1**

Validate Windows process creation telemetry collection and investigate process execution using Sysmon and Wazuh.


Test performed:

- Executed Start-Process notepad.exe in Windows PowerShell.
- Confirmed Sysmon Event ID 1 in the Windows Operational event log.
- Verified that the Wazuh agent forwarded the event to the Wazuh Manager.
- Retrieved the recorded event from archives.json.


Investigation findings:

- Executed process: notepad.exe
- Parent process: powershell.exe
- Endpoint: Windows-10-test
- Sysmon Event ID: 1
- Event collection: Successful



<img width="1874" height="628" alt="image" src="https://github.com/user-attachments/assets/4950fcea-a932-497e-85f3-09bfccd910f8" />

<img width="934" height="300" alt="image" src="https://github.com/user-attachments/assets/78042bf2-092c-462d-a411-cb6089d1915f" />


Investigation Findings:
Sysmon Event ID 1 captured the execution of notepad.exe initiated through Windows PowerShell on the Windows-10-test endpoint. The event recorded the executable path, command line, and parent process (powershell.exe). Wazuh Agent 001 successfully forwarded the telemetry to the Wazuh Manager, where it was verified in archives.json. The activity was classified as expected lab behavior, and no corresponding security alert was observed in Wazuh Threat Hunting.



**2. Network connection monitoring. Sysmon Event ID 3**

Objective: Monitor outbound network connections and investigate the process, source IP, destination IP, port, and protocol using Sysmon and Wazuh.
Test performed:

1. Executed Test-NetConnection 1.1.1.1 -Port 443 on the Windows 10 VirtualBox VM.
2. Confirmed Sysmon Event ID 3 in Windows Event Logs.
3. Verified that Wazuh received and archived the event in /var/ossec/logs/archives/archives.json.
4. Examined the process and network connection metadata.


<img width="1283" height="391" alt="image" src="https://github.com/user-attachments/assets/553b8b0a-c37b-4a4c-804f-83e41827c62d" />

<img width="1320" height="516" alt="image" src="https://github.com/user-attachments/assets/16e2a407-2ec7-45c3-864f-a1e1912a1741" />


Investigation Findings:
Sysmon Event ID 3 recorded an outbound TCP connection initiated by powershell.exe from 10.0.2.15:49754 to 1.1.1.1:443. The event was successfully collected by Wazuh Agent 001 and archived in the Wazuh Manager's archives.json file. Investigation confirmed that the connection matched the controlled Test-NetConnection command. The activity was assessed as legitimate network testing, with no evidence of malicious behavior.


**3. File creation monitoring. Sysmon Event ID 11**

Objective: Validate Windows file creation monitoring using Sysmon and Wazuh SIEM.
Test performed:

1. Created a harmless text file in the Windows Downloads directory using PowerShell.
2. Verified Sysmon Event ID 11 in Windows Event Logs.
3. Confirmed successful ingestion and archiving in the Wazuh Manager.
4. Investigated the creating process, target filename, and user account

<img width="1053" height="374" alt="image" src="https://github.com/user-attachments/assets/8f869d86-f9a7-42b1-a530-3f63a4c089c6" />

<img width="1084" height="387" alt="image" src="https://github.com/user-attachments/assets/ec1c9bc3-1c91-4b9d-a1f7-18106ab61d88" />


Investigation Findings:
Sysmon Event ID 11 recorded the creation of C:\Users\User1\Downloads\sysmon-file-test.txt by powershell.exe, executed under DESKTOP-FIP88AS\User1. Wazuh Agent 001 successfully forwarded the event to the Wazuh Manager, where it was confirmed in archives.json. The file creation matched the controlled PowerShell test and was classified as expected, benign activity. A corresponding Wazuh security alert was not confirmed.

**4. Windows Registry modification monitoring. Sysmon Event ID 12/13**

Windows Registry monitoring using Sysmon Event IDs 12 and 13. A controlled registry key creation was successfully recorded and verified in Wazuh, while a registry value modification was confirmed locally in Sysmon. The test highlighted the importance of tuning monitoring rules for effective security visibility.

<img width="936" height="385" alt="image" src="https://github.com/user-attachments/assets/c06e517f-9a90-44b0-ae55-ad3cc1fb6b76" />

<img width="1411" height="388" alt="image" src="https://github.com/user-attachments/assets/0e36c725-8912-44d2-b5cc-82396d77081e" />


Investigation Findings:
Sysmon Event ID 12 successfully captured the creation of the registry key HKCU\Software\SOC-Lab\RegistryTest02 by powershell.exe on the Windows-10-test endpoint. The event was collected by Wazuh Agent 001 and verified in the Wazuh Manager's archives.json file.


## 7. Challenges Encountered and Troubleshooting

During the deployment of the **SOC Automation Lab using Wazuh SIEM, TheHive, and Google Cloud Platform (GCP)**, I encountered several technical challenges related to cloud infrastructure, SSH authentication, network security, package dependencies, and Java runtime compatibility.

 ### Challenges Encountered and Troubleshooting

During the deployment of my **SOC Automation Lab using Wazuh SIEM, TheHive, and Shuffle SOAR on Google Cloud Platform (GCP)**, I encountered several technical challenges involving cloud infrastructure, SSH authentication, Linux package management, Java compatibility, and service configuration.

**1. SSH Authentication Failure**

**Problem:**
- Encountered `Permission denied (publickey)` when connecting to Google Cloud virtual machines through Windows PowerShell.
- Direct SSH connections using Linux usernames and the root account were unsuccessful.

**Root Cause:**
- Google Cloud OS Login was enabled, requiring authorized SSH keys and appropriate account permissions.

**Solution:**
- Installed and configured Google Cloud CLI.
- Authenticated using the Google account associated with the cloud project.
- Used `gcloud compute ssh` to establish an authenticated connection.

**Outcome:** Successfully established SSH access to the cloud-hosted Linux server.

**2. Windows PowerShell Execution Policy Restriction**

**Problem:**
- Encountered a `PSSecurityException` because PowerShell blocked the execution of `gcloud.ps1`.

**Solution:**
- Used `gcloud.cmd` instead of the PowerShell script to bypass the execution-policy restriction without modifying system security settings.

**Outcome:** Successfully connected to the Google Cloud VM through Windows PowerShell.

**3. Wazuh Dashboard HTTPS Configuration**

**Challenge:**
- Needed to configure HTTPS access to the Wazuh Dashboard hosted on Google Cloud.

**Troubleshooting:**
- Investigated Google Cloud firewall rules and HTTPS traffic permissions.
- Checked the requirements for TCP port `443` and Wazuh Dashboard connectivity.

**Outcome:** Established access to the cloud-hosted Wazuh Dashboard.

**4. TheHive Package Dependency Error**

**Problem:**
- Encountered `Unable to locate package` while installing TheHive dependencies on Debian 13 (Trixie).

**Solution:**
- Updated the Debian package repositories.
- Installed the remaining required dependencies without the unavailable package.

**Outcome:** Successfully completed the initial dependency installation.

**5. Java Package Availability and Compatibility**

**Problem:**
- Java was not installed on the Debian 13 virtual machine.
- The required Java 11 and Java 17 packages were unavailable through the configured default repositories.

**Solution:**
- Added the Amazon Corretto package repository.
- Successfully installed Java 11 and Java 17.
- Used `update-alternatives` to investigate Java runtime selection.

**Outcome:** Both required Java versions were installed successfully, with default runtime configuration identified as an important requirement for Cassandra.

**6. Apache Cassandra Repository Configuration**

**Challenge:**
- Needed to configure an external Apache Cassandra repository because the required version was not available through the original package configuration.

**Solution:**
- Imported the Apache Cassandra GPG signing keys.
- Configured the Cassandra 4.1 repository.
- Updated APT package indexes and verified package availability.

**Outcome:** Successfully configured the repository and identified Cassandra version `4.1.12` as the installation candidate.

**7. Apache Cassandra Installation and Verification**

**Challenge:**
- Required a compatible Cassandra database to support TheHive incident and case management.

**Solution:**
- Installed Apache Cassandra 4.1.12.
- Verified the package installation using `dpkg`.
- Checked the Cassandra service using `systemctl`.

**Outcome:** Successfully installed Cassandra 4.1.12 and confirmed that the service was running.

**8. Cassandra Memory Configuration**

**Challenge:**
- Observed Cassandra consuming approximately 4.3 GB of RAM.
- Identified the need to manage memory allocation before running Cassandra, Elasticsearch, and TheHive together.

**Troubleshooting:**
- Checked system memory availability using `free -h`.
- Investigated Cassandra JVM heap settings.
- Identified the recommended initial heap, maximum heap, and young-generation memory settings.

**Status:** Memory requirements were assessed, with final JVM tuning and verification remaining part of the deployment process.

**9. Elasticsearch Repository Configuration**

**Problem:**
- Encountered `Permission denied` when attempting to execute an Elasticsearch APT repository configuration file directly.

**Root Cause:**
- The `.list` configuration file was mistakenly treated as an executable command.

**Solution:**
- Used Linux file-reading commands to inspect the repository configuration.
- Reviewed the Elasticsearch repository URL and signing-key configuration.

**Outcome:** Improved understanding of Linux configuration files, repository management, and command execution.

**10. Elasticsearch Service Not Running**

**Problem:**
- After installing Elasticsearch, the service status showed:

`Active: inactive (dead)`

**Root Cause:**
- Elasticsearch was installed but had not been started and enabled as a system service.

**Troubleshooting:**
- Identified the inactive service using `systemctl status elasticsearch`.
- Determined the required service startup and verification steps.

**Status:** Elasticsearch startup and operational verification remain to be confirmed.

---

##  Key Skills and Learning Outcomes

Through these challenges, I gained practical experience in:

- **Google Cloud Platform:** Virtual machine deployment, networking, and cloud infrastructure management.
- **SSH Security:** Public-key authentication, Google Cloud OS Login, and secure remote administration.
- **Linux Administration:** Debian package management, system services, and troubleshooting.
- **Repository Management:** Configuring APT repositories and GPG signing keys.
- **Java Runtime Management:** Installing and managing Java 11 and Java 17 using Amazon Corretto.
- **Database Administration:** Installing and verifying Apache Cassandra.
- **Resource Management:** Monitoring system memory and investigating JVM heap allocation.
- **SIEM and Incident Response Infrastructure:** Configuring Wazuh and preparing TheHive for centralized incident management.
- **Problem-Solving:** Diagnosing configuration errors and implementing practical troubleshooting solutions.

---






## 12. Project Conclusion
Project Achievements
Technical Skills Demonstrated
Security Automation Benefits
Future Improvements
