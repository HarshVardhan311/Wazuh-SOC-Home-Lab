Lab 03 – Windows File Integrity Monitoring (FIM)

Objective
Configure Wazuh File Integrity Monitoring (FIM) to monitor a custom directory on a Windows endpoint and investigate file creation, modification, and deletion events.

Environment
- Endpoint: Windows laptop
- Monitoring agent: Wazuh Windows Agent
- SIEM: Wazuh Manager and Dashboard running on Ubuntu
- Test directory: `C:\FIM-Lab`

Configuration
1. Verified that the Wazuh agent service was running.
2. Located the `<syscheck>` section in the Windows agent configuration file (`ossec.conf`).
3. Added a custom monitoring directory:

xml
<!-- Lab 03: Our custom monitoring directory -->
<directories realtime="yes">C:\FIM-Lab</directories>


4. Restarted the Wazuh agent service to apply the configuration.

The `realtime="yes"` option enables real-time monitoring of the specified directory.

Tests Performed

File                                                  Action                                              Result

test1.txt                                             Created too shortly after configuring FIM.          Its initial creation event was not captured. The file appeared in the inventory later after a rescan
test1.txt                                             Modified by appending text                          Detected by Wazuh as modified
test1.txt                                             Deleted                                             Deletion detected
test2.txt                                             Created after FIM was running Detected by Wazuh     Creation detected
test2.txt                                             Deleted                                             Deletion detected

Observation: The initial creation of `test1.txt` occurred very soon after setting up monitoring, and its creation event was not captured during the initial test. Its later appearance in the inventory confirmed that Wazuh was tracking the file.

Observations

- Wazuh detected file modification and deletion events.
- Wazuh detected the creation and subsequent deletion of `test2.txt`.
- Events were visible in the File Integrity Monitoring dashboard.
- The events included the agent name, file path, event action, and rule information.
- MD5, SHA-1, and SHA-256 hash values were available in the event details.
- For `test2.txt`, the hash values recorded at creation and deletion were identical because its contents were not modified between those events.

Key Learnings

- File Integrity Monitoring helps identify unexpected changes to files and directories.
- File creation, modification, and deletion are distinct events that may require investigation.
- Hashes can help identify files and compare their contents across events.
- A file modification is not automatically malicious; the account, process, timing, file location, and surrounding activity must also be investigated.
- FIM events provide useful evidence, but they do not independently
