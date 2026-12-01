\# Open-Source Municipal SOC Lab: Wazuh SIEM &amp; Endpoint Telemetry 
\*\*Work Role Alignment:\*\* CISA NICE Framework — Defensive Cybersecurity (\*\*PD-WRL-001\*\*) [1] 
\*\*Primary Standards:\*\* NIST CSF 2.0 (DE.CM, RS.RP) [2] | NIST SP 800-53 Rev. 5 (AC-3, AU-6, IR-4, SC-7) [2] | MITRE ATT&amp;CK (T1110) [3] 

--- 

## 1\. Executive Summary Local government agencies and smaller municipalities across North Carolina frequently face lean IT operational budgets and cannot justify enterprise commercial SIEM licensing costs, yet still require continuous endpoint visibility and rapid threat detection [4-6]. This lab demonstrates the end-to-end deployment of an open-source security operations center (SOC) pipeline using \*\*Wazuh SIEM v4.14\*\* deployed on a private virtualized subnet [6-8]. The environment ingests live endpoint telemetry from Linux server infrastructure, monitors system authentication logs (\`/var/log/auth.log\`), and automates alert escalation for credential brute-force attacks [3, 8, 9]. By leveraging open-source defensive tooling, public-sector organizations can satisfy core NIST monitoring controls, establish audit baselines, and protect citizen services without ongoing software licensing overhead [6, 10].

--- 

## 2\. Framework &amp; Compliance Mapping 
| Standard / Framework | Control / TTP ID | Implementation Description | 
| :--- | :--- | :--- | 
| \*\*CISA NICE Framework\*\* | \*\*PD-WRL-001\*\* (Defensive Cybersecurity) [1] | System activity monitoring, log analysis, and incident validation [11]. | 
| \*\*NIST CSF 2.0\*\* | \*\*DE.CM\*\* (Continuous Monitoring) [2] | Real-time agent ingestion of authentication logs and endpoint status [8, 12]. | 
| \*\*NIST CSF 2.0\*\* | \*\*RS.RP\*\* (Incident Response Execution) [2] | Triage and severity escalation of repeated failed authentication events [3]. | 
| \*\*NIST SP 800-53 Rev. 5\*\* | \*\*AU-6\*\* (Audit Review, Analysis, &amp; Reporting) [2] | Centralized indexing and visualization of system access attempts [3, 10]. | 
| \*\*NIST SP 800-53 Rev. 5\*\* | \*\*AC-3\*\* (Access Enforcement) [2] | Detecting unauthorized access attempts and invalid user requests [3]. | 
| \*\*MITRE ATT&amp;CK\*\* | \*\*T1110\*\* (Brute Force / Credential Access) [3] | Rule triggers on repeated failed authentication attempts within a short window [3]. | 

--- 

## 3\. Network Architecture &amp; Telemetry Pipeline The lab is hosted locally on \*\*VMware Workstation Pro\*\* utilizing an isolated NAT virtual network (\*\*VMnet8\*\*) [9, 13]:
