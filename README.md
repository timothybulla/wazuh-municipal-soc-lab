\# Open-Source Municipal SOC Lab: Wazuh SIEM &amp; Endpoint Telemetry
\*\*Work Role Alignment:\*\* CISA NICE Framework — Defensive Cybersecurity (\*\*PD-WRL-001\*\*) 
\*\*Primary Standards:\*\* NIST CSF 2.0 (DE.CM, RS.RP)  | NIST SP 800-53 Rev. 5 (AC-3, AU-6, IR-4, SC-7)  | MITRE ATT&amp;CK (T1110) 

--- 

## 1\. Executive Summary Local government agencies and smaller municipalities across North Carolina frequently face lean IT operational budgets and cannot justify enterprise commercial SIEM licensing costs, yet still require continuous endpoint visibility and rapid threat detection. This lab demonstrates the end-to-end deployment of an open-source security operations center (SOC) pipeline using \*\*Wazuh SIEM v4.14\*\* deployed on a private virtualized subnet. The environment ingests live endpoint telemetry from Linux server infrastructure, monitors system authentication logs (\`/var/log/auth.log\`), and automates alert escalation for credential brute-force attacks. By leveraging open-source defensive tooling, public-sector organizations can satisfy core NIST monitoring controls, establish audit baselines, and protect citizen services without ongoing software licensing overhead.

--- 

## 2\. Framework &amp; Compliance Mapping 
| Standard / Framework | Control / TTP ID | Implementation Description | 
| :--- | :--- | :--- | 
| \*\*CISA NICE Framework\*\* | \*\*PD-WRL-001\*\* (Defensive Cybersecurity) | System activity monitoring, log analysis, and incident validation. | 
| \*\*NIST CSF 2.0\*\* | \*\*DE.CM\*\* (Continuous Monitoring) | Real-time agent ingestion of authentication logs and endpoint status. | 
| \*\*NIST CSF 2.0\*\* | \*\*RS.RP\*\* (Incident Response Execution) | Triage and severity escalation of repeated failed authentication events. | 
| \*\*NIST SP 800-53 Rev. 5\*\* | \*\*AU-6\*\* (Audit Review, Analysis, &amp; Reporting) | Centralized indexing and visualization of system access attempts. | 
| \*\*NIST SP 800-53 Rev. 5\*\* | \*\*AC-3\*\* (Access Enforcement) | Detecting unauthorized access attempts and invalid user requests. | 
| \*\*MITRE ATT&amp;CK\*\* | \*\*T1110\*\* (Brute Force / Credential Access) | Rule triggers on repeated failed authentication attempts within a short window. | 

--- 

## 3\. Network Architecture &amp; Telemetry Pipeline The lab is hosted locally on \*\*VMware Workstation Pro\*\* utilizing an isolated NAT virtual network (\*\*VMnet8\*\*):
\`\`\`text +---------------------------------------+ | Host OS (Windows 11 Pro) | | Subnet Gateway &amp; NAT Internet | +---------------------------------------+ | v +---------------------------------------+ | VMnet8 Virtual Switch | | 192.168.225.0/24 (NAT) | +---------------------------------------+ / \\ (Telemetry TCP 1514/1515) (Monitored Subnet) / \\ v v +-----------------------------+ +-----------------------------+ | Wazuh SIEM VM | | Target Endpoint 01 | | (Amazon Linux 2023) | | (Ubuntu Server 26.04 LTS) | | 192.168.225.128 | | 192.168.225.130 | | Manager / Indexer / Portal | | Agent v4.14.11 (Active) | +-----------------------------+ +-----------------------------+ | [ Future Target Endpoint 02 ] [ Windows 11 + Sysmon (DHCP) ] \`\`\`
