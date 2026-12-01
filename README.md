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

\`\`\`mermaid 
graph TD 

  Host["Host OS (Windows 11 Pro)<br />NAT Gateway &amp; Internet"] --&gt; VMnet8["VMware Virtual Switch (VMnet8)<br />Subnet: 192.168.225.0/24"] 

  VMnet8 --&gt;|Telemetry TCP 1514/1515| Wazuh["Wazuh SIEM VM (Amazon Linux 2023)<br />IP: 192.168.225.128<br />Manager / Indexer / Dashboard"] 
  VMnet8 --&gt;|Monitored Subnet| Ubuntu["Target Endpoint 01 (Ubuntu Server 26.04)<br />IP: 192.168.225.130<br />Wazuh Agent v4.14 (Active)"] 

  Ubuntu -.-&gt;|Planned Next Step| Win11["Target Endpoint 02 (Windows 11 Enterprise)<br />Sysmon Process Telemetry (Event ID 4688)"] 

  style Wazuh fill:#1f425f,stroke:#fff,stroke-width:2px,color:#fff 
  style Ubuntu fill:#2b7489,stroke:#fff,stroke-width:2px,color:#fff 
  style Win11 fill:#4a5568,stroke:#cbd5e0,stroke-dasharray: 5 5,color:#fff
  
