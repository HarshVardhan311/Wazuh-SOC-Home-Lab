Windows Authentication Monitoring and Investigation

1. Objective
Monitor Windows authentication activity using Wazuh and investigate successful and failed login attempts.

2. Lab Environment
- Host OS: Windows
- SIEM: Wazuh
- Virtual machine: Ubuntu
- Log source: Windows Security Event Logs

3. Events Monitored

Event ID Description
4624 Successful logon
4625 Failed logon

4. Implementation

- Generated controlled failed login attempts on the Windows machine.
- Verified Event ID 4625 in Windows Security logs.
- Located the corresponding events in Wazuh Threat Hunting.
- Identified normalized event fields in the Wazuh v5 event data.
- Created an authentication monitoring visualization.
- Created a failed logons over time visualization.
- Added the visualizations to a Wazuh dashboard.

5. Investigation and Observations

Authentication Activity

- Observed multiple failed authentication events (4625).
- Observed successful authentication events (4624).
- Examined the sequence of failed and successful logons.

Source Addresses

- Observed `127.0.0.1` (IPv4 loopback).
- Observed `::1` (IPv6 loopback).
- Both addresses represent local-machine communication.

Logon Type

- Successful logons examined used Logon Type 2 (Interactive).

6. Analysis

The recorded events demonstrate both successful and unsuccessful local interactive authentication activity.

The failed attempts were consistent with deliberately generated incorrect-password attempts during testing. The available evidence does not establish malicious activity or account compromise.

7. Limitations and Further Investigation

Additional event correlation would be required to investigate:
- Process activity following authentication.
- Account activity after successful logon.
- Whether authentication attempts originated from expected users and processes.
- Whether similar activity occurs from remote addresses.

8. Skills Practised

- Windows Security Event IDs
- Wazuh event investigation
- SIEM dashboard creation
- Authentication monitoring
- Event correlation
- Evidence-based incident assessment

9. Tools Used
- Wazuh
- Windows Security Event Viewer
