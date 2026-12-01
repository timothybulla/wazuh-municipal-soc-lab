wazuh-municipal-soc-lab/ 
├── README.md # Master project walkthrough and executive brief 
├── LICENSE # Open-source license (e.g., MIT) 
├── .gitignore # Exclude OS cache, temporary files, and sensitive logs 
│ 
├── docs/ 
│ ├── architecture-topology.png # Network diagram (VMnet8, Wazuh Manager, Target VMs) 
│ ├── incident-response-runbook.md # Standard operating procedure (SOP) for brute-force triage 
│ └── public-sector-value-brief.pdf # Optional 1-page executive memo for leadership 
│ 
├── rules/ 
│ ├── custom-ssh-rules.xml # Custom Wazuh detection rules &amp; alert escalations 
│ └── sysmon-config.xml # Windows Sysmon configuration (planned milestone) 
│ 
├── scripts/ 
│ ├── deploy-agent-ubuntu.sh # Sanitized bash script used to enroll target endpoints 
│ └── simulate-brute-force.sh # Controlled attack simulation script 
│ 
└── screenshots/ 
  ├── 01-vmnet8-network-config.png # Proof of NAT virtual switch configuration 
  ├── 02-agent-active-status.png # Wazuh dashboard verifying 0% packet loss &amp; active agent 
  ├── 03-initial-ssh-failure.png # Rule 5710 individual authentication failure event 
  ├── 04-brute-force-escalation.png # Rule 5763 threshold escalation &amp; MITRE T1110 tag
  └── 05-event-json-expanded.png # Expanded telemetry (source IP, timestamp, user context)
