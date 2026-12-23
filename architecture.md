Wazuh-SOC Home Lab
Lab Environment
Endpoint 1        Windows        Monitored Endpoint
Endpoint 2        Ubuntu Server  Wazuh server and monitored endpoint
SIEM              Wazuh          Security monitoring and event analysis

Architecture
Windows runs the Wazuh Agent and forwards configured security events
Ubuntu runs Wazuh Manager, Indexer and Dashboard
Ubuntu also runs a wazuh monitor to monitor its own activity
The analyst uses the Wazuh dashboard to examine events and alerts

Project Scope
1. Windows authentication event investigation.
2. File Integrity Monitoring.
3. Process monitoring.
4. Linux authentication event investigation.
5. A final investigation report based on collected evidence.

