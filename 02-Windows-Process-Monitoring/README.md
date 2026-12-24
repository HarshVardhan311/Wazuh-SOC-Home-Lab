Lab 02 – Windows Process Monitoring using Wazuh

1. Objective

The objective of this lab was to monitor Windows process creation events using Wazuh and investigate process execution activity.

The lab focused on:
- Monitoring Windows Event ID 4688.
- Enabling process creation auditing.
- Capturing process command-line information.
- Investigating parent-child process relationships.
- Understanding Windows user privileges and security context.

2. Environment

- Host OS: Windows
- SIEM: Wazuh
- Wazuh Manager: Ubuntu Server VM
- Wazuh Agent: Windows laptop
- Agent name: harsh-laptop

3. Configuration

Step 1: Enable Process Creation Auditing

Executed the following command in an elevated PowerShell session:

```powershell
auditpol /set /subcategory:"Process Creation" /success:enable
```

This enabled Windows auditing for successful process creation events.

Step 2: Enable Command-Line Logging

Executed:

```powershell
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit" /v ProcessCreationIncludeCmdLine_Enabled /t REG_DWORD /d 1 /f
```

This enabled the inclusion of process command-line information in Event ID 4688.

4. Event Investigation – Event ID 4688

Event ID 4688 is generated when a new process is created.

The following information was investigated:

- New process name
- Creator (parent) process name
- Process command line
- Account associated with process creation

I verified that Windows was generating Event ID 4688 events and that Wazuh was receiving them.

5. Process Lineage Investigation

I tested different ways of launching applications to understand parent-child process relationships.

Test 1: Launching Notepad from the Desktop

Observed process relationship:

```text
explorer.exe
    └── notepad.exe
```

Test 2: Launching Notepad through PowerShell

Observed process relationship:

```text
powershell.exe
    └── notepad.exe
```

Test 3: Executing whoami through CMD

Command executed:

```powershell
cmd.exe /c whoami
```

Observed process relationship:

```text
powershell.exe
    └── cmd.exe
          └── whoami.exe
```

This demonstrated how process lineage can help an analyst understand how a process was initiated.

6. Understanding Windows Security Context

I executed:

```powershell
whoami /all
```

This command displayed the current user's SID, group memberships, privileges and integrity level.

Important observations:

-Administrators – Group used for deny only: The process was running with a filtered UAC token. Membership in the Administrators group did not mean the current process had an elevated administrator token.
- Medium Mandatory Level: The process was running at the normal medium integrity level, typical of a non-elevated desktop process.
- SeShutdownPrivilege – Disabled: The privilege was present in the token but was not currently enabled for use by the process.

This helped me understand the difference between privileges assigned to a process token and privileges currently enabled.

7. Wazuh Investigation

I used the Wazuh Explore interface to investigate process creation events.

Query used:

```text
wazuh.agent.name: "harsh-laptop" and event.code: "4688"
```

I also explored process-related fields:

- `process.name`
- `process.args`
- `process.command_line`

These fields helped identify the executable, its arguments and the complete command line.

8. Security Analysis and Learnings

During the investigation, I learned:

1. Process creation events provide visibility into executable activity on a Windows endpoint.
2. Parent-child process relationships help reconstruct process
