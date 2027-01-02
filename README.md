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

Dashboards' firewall rule was configured with a specific trusted source IP address with /32 subnet rather than unrestricted access from the internet.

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
- **Automatic Alert Forwarding :** Configure Wazuh's built-in Shuffle integration to automatically forward security alerts.
- **Incident Automation :** Integrate Shuffle with TheHive to automate alert enrichment, incident creation, and SOC analyst notifications.

<img width="1893" height="753" alt="image" src="https://github.com/user-attachments/assets/5fa9f438-03b4-4561-94b5-8fafc67c850b" />

**Shuffle SOAR to TheHive Integration**

**Objective:** Establish automated security alert forwarding between Shuffle SOAR and TheHive to support centralized alert management, faster security investigations, and efficient incident response.

**Implementation Steps:**

- **TheHive API Configuration:** Configured API authentication to enable secure communication between Shuffle SOAR and TheHive.
- **TheHive Application Integration:** Added and configured the TheHive application within the Shuffle automation workflow.
- **Alert Creation Automation:** Configured the `post_create_alert` action to automatically create security alerts in TheHive.
- **Alert Data Mapping:** Mapped Wazuh alert details, including event title, description, severity, source reference, and classification tags, to TheHive alert fields.
- **Connectivity Testing:** Verified communication between Shuffle and TheHive through successful API requests.
- **Workflow Execution Verification:** Generated controlled Wazuh file integrity monitoring alerts and confirmed successful execution of the Shuffle workflow.
- **TheHive Alert Verification:** Confirmed that TheHive returned HTTP status code `201 (Created)` and successfully received the generated security alerts.

<img width="1915" height="878" alt="image" src="https://github.com/user-attachments/assets/2fce8874-6bb1-43b9-99e3-69bc748b0f65" />

  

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
7. Successful authentication monitoring.
8. Failed authentication monitoring.
9. User account creation monitoring.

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

Monitor outbound network connections and investigate the process, source IP, destination IP, port, and protocol using Sysmon and Wazuh.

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

Validate Windows file creation monitoring using Sysmon and Wazuh SIEM.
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


**5. DNS query monitoring. Sysmon Event ID 22**

Monitor DNS queries generated by the Windows endpoint and validate centralized telemetry collection through Wazuh SIEM.

- Generated DNS activity on the Windows 10 test machine.
- Verified Sysmon Event ID 22 in Windows Event Viewer.
- Confirmed DNS query events were forwarded by Wazuh Agent 001.
- Examined /var/ossec/logs/archives/archives.json on the Wazuh Manager.

<img width="513" height="275" alt="image" src="https://github.com/user-attachments/assets/7066aa48-8e03-4e94-82d6-eaa327190ebb" />

<img width="1911" height="897" alt="image" src="https://github.com/user-attachments/assets/93054d7a-b03c-43df-92e2-c222e1a84c5c" />



Investigation Findings:
Multiple DNS queries were successfully captured, including requests for ecs.office.com and outlook.office.com. The logs contained queried domains, process names, DNS resolution results, and endpoint information.

**6. Process access monitoring. Sysmon Event ID 10**


Detect and investigate inter-process access activity on a Windows endpoint using Sysmon and Wazuh SIEM.


Implementation:

- Identified that Sysmon Event ID 10 monitoring was disabled by an empty inclusion rule.
- Backed up and modified the Sysmon XML configuration to monitor access to notepad.exe.
- Successfully validated and reloaded the updated Sysmon configuration.
- Verified ProcessAccess events in Windows Event Viewer.
- Confirmed centralized event collection in the Wazuh Manager's archives.json file.


<img width="1848" height="327" alt="image" src="https://github.com/user-attachments/assets/91c3fbd0-1acd-4b29-be7d-0833d08d3bfb" />

<img width="1913" height="893" alt="image" src="https://github.com/user-attachments/assets/15d9403e-d4b8-4f0d-b5c6-a9e57451caeb" />


Sysmon recorded VBoxService.exe accessing notepad.exe with the access mask 0x1400. The event included source and target process identifiers, user context, granted access permissions, and call trace information.
The activity was consistent with legitimate VirtualBox Guest Additions behavior.

**7. Successful authentication monitoring. Event ID 4624**

Monitor successful Windows authentication events and verify centralized security telemetry collection using Wazuh SIEM.


Implementation:

- Examined the Windows Security event log on the Windows 10 VirtualBox endpoint.
- Identified successful authentication events using Windows Event ID 4624.
- Verified that the Wazuh agent was collecting Windows Security logs.
- Queried the Wazuh Manager's archives.json file to validate event ingestion.


<img width="1185" height="395" alt="image" src="https://github.com/user-attachments/assets/43077c68-176d-4b3f-9c61-4079f4f2a98f" />

<img width="1115" height="323" alt="image" src="https://github.com/user-attachments/assets/e4445e5c-d387-4658-a19c-b5f47723d761" />


Investigation Findings:
The Windows endpoint successfully recorded multiple authentication events. A search of the Wazuh Manager archives returned 64 matching Event ID 4624 records, confirming centralized collection of successful logon telemetry.


**8. Failed authentication monitoring. Event ID 4624**

Detect failed Windows authentication attempts and validate centralized event collection and alert generation using Wazuh SIEM.


Implementation:

- Created a dedicated local Windows test account, SOC-Lab-Test.
- Simulated a failed interactive authentication using deliberately incorrect credentials.
- Verified Windows Security Event ID 4625 in Event Viewer.
- Confirmed successful forwarding to the Wazuh Manager through Agent 001.
- Examined the event in /var/ossec/logs/archives/archives.json.

<img width="1676" height="495" alt="image" src="https://github.com/user-attachments/assets/ad731d99-e8a5-4717-9ce8-f51d9157c4b4" />


Investigation Findings:
The failed authentication attempt generated Windows Event ID 4625. The event identified SOC-Lab-Test as the targeted account, Logon Type 2 (Interactive), and failure substatus 0xC000006A, indicating an incorrect password.
Wazuh generated alert Rule ID 60122 "Logon Failure - Unknown user or bad password," with severity level 5


**9. User account creation monitoring. Event ID 4720**

Detect the creation of new Windows user accounts and validate centralized security event collection and alert generation using Wazuh SIEM.


Implementation:

- Created a dedicated local Windows test account named SOC-Lab-Test02 using PowerShell.
- Verified account creation through Windows Security Event ID 4720.
- Confirmed that Wazuh Agent 001 forwarded the event from the Windows-10-test endpoint to the Wazuh Manager.
- Examined the event in /var/ossec/logs/archives/archives.json.


<img width="1036" height="211" alt="image" src="https://github.com/user-attachments/assets/36696af9-15bb-41b1-816f-0a0e1497d664" />


Investigation Findings:
Windows Security Event ID 4720 recorded the creation of the local account SOC-Lab-Test02 by User1 on January 1, 2027, at 3:43:01 PM.
Wazuh successfully detected the event and generated the following alert:

- Rule ID: 60109
- Rule Description: User account enabled or created
- Alert Level: 8
- MITRE ATT&CK Technique: T1098, Account Manipulation
- Affected Endpoint: Windows-10-test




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
This project successfully demonstrated the design, deployment, and integration of a Security Operations Center (SOC) automation and investigation lab using Wazuh SIEM, Shuffle SOAR, TheHive, and Google Cloud Platform (GCP).
The lab established a centralized environment for collecting security telemetry, detecting suspicious activities, automating alert processing, and supporting incident investigations.
Key achievements included:

- Deployed and configured cloud-hosted security monitoring and automation infrastructure.
- Integrated a Windows 10 VirtualBox endpoint with Wazuh for centralized security monitoring.
- Collected and analyzed Windows Security and Sysmon telemetry, including DNS queries, process access, registry modifications, authentication events, and user account creation.
- Configured Wazuh detection rules and verified security alerts against controlled test activities.
- Integrated Wazuh with Shuffle using webhook-based alert forwarding.
- Successfully automated the creation of Wazuh-generated file integrity alerts in TheHive.
- Documented investigation findings, detection results, and troubleshooting procedures.
Technical Skills Demonstrated
The project strengthened practical skills across several cybersecurity domains:

- SIEM Administration: Wazuh agent deployment, log ingestion, security monitoring, and alert investigation.
- Security Telemetry Analysis: Windows Event IDs, Sysmon monitoring, authentication analysis, and endpoint activity investigation.
- SOAR Automation: Webhook integration, Shuffle workflow configuration, and automated alert processing.
- Incident Management: TheHive alert creation, security event triage, and investigation preparation.
- Cloud Infrastructure: Google Cloud virtual machines, firewall configuration, SSH authentication, and network connectivity.
- System Administration: Linux troubleshooting, Docker services, Windows PowerShell, and configuration management.
- Threat Detection: Interpreting security events, validating detection rules, and understanding MITRE ATT&CK mappings.
Security Automation Benefits
Integrating Wazuh, Shuffle, and TheHive demonstrated how security monitoring and automation can work together to improve SOC operations.
The implemented workflow reduced the need to manually transfer qualifying alerts between platforms and established a foundation for consistent alert handling.
Centralized telemetry collection also provided greater visibility into endpoint activities, enabling analysts to investigate authentication failures, account changes, file modifications, and process behavior.
Future Improvements
Several enhancements could further develop the lab into a more comprehensive SOC investigation environment:

1. PowerShell Script Block Monitoring: Complete troubleshooting and validation of Windows Event ID 4104 collection in Wazuh.
2. Automated Incident Enrichment: Integrate threat intelligence services to enrich alerts with indicators of compromise and reputation information.
3. Advanced Detection Rules: Develop custom Wazuh rules for brute-force attempts, suspicious PowerShell activity, and privilege escalation.
4. Automated Case Management: Extend Shuffle workflows to create and enrich investigation cases in TheHive.
5. Incident Response Automation: Implement controlled response actions with appropriate safeguards and analyst approval.
6. SOC Dashboards: Develop visualizations for security event trends, alert severity, and incident activity.
7. Additional Endpoints: Expand telemetry collection across multiple Windows and Linux systems.
Final Reflection
This hands-on project provided valuable experience in building and troubleshooting an integrated SOC monitoring and automation environment.
Beyond deploying security tools, the project emphasized the importance of validating telemetry, understanding detection logic, investigating security events, and ensuring reliable communication between security platforms.
The experience strengthened my understanding of SOC operations, SIEM monitoring, SOAR automation, security investigations, and incident response workflows, while establishing a foundation for further development of advanced threat detection and automated security operations.

