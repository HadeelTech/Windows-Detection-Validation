# Windows Detection Validation

## Work Documentation – Lab Environment Setup and Initial Tool Validation

**Project:** Windows Detection Validation  
**Environment:** Windows 11 Virtual Machine  
**Virtualization Platform:** Oracle VirtualBox  
**Documentation Period:** Initial Environment Setup – 13 November 2026  
**Status:** Initial setup completed; detection validation implementation in progress.

---

# 1. Lab Environment Preparation

## 1.1 Virtual Machine Configuration

A dedicated Windows 11 virtual machine was established to provide a controlled environment for Windows endpoint monitoring and detection experiments.

The virtual machine was created using Oracle VirtualBox with the following resource allocation:

| Configuration | Value |
|---|---|
| Virtual Machine Name | WIN11-LAB |
| Operating System | Windows 11 Home |
| Virtualization Platform | Oracle VirtualBox |
| Processor Allocation | 4 vCPUs |
| Memory Allocation | 4096 MB |
| Virtual Disk | 50 GB |
| Disk Allocation | Dynamically allocated |
| Network Adapter | NAT |
| Local Account | vboxuser |

The virtual machine provides an isolated guest operating system for configuring monitoring tools, collecting Windows event logs, and conducting controlled detection experiments.

The NAT network configuration provides network access for operating system updates and downloading required tools. It does not represent a fully isolated network environment. Network-dependent experiments are therefore intended to use restricted local or private network configurations, with unnecessary connectivity disabled where appropriate.

## 1.2 Lab Environment Preparation

After Windows installation, the operating system was prepared for the project.

The initial preparation included:

- Confirming access to the Windows desktop and administrative PowerShell.
- Preparing the virtual machine for security tool installation.
- Establishing a dedicated workspace for project files.
- Separating configuration files, tools, logs, and generated reports.

The virtual machine serves as the endpoint under observation throughout the project.

---

# 2. Project Workspace Organization

A dedicated project directory was created under the Windows user profile:

```text
C:\Users\vboxuser\WinDetect-Lab
```

The workspace was organized into separate directories according to their intended responsibilities.

The main directories include:

| Directory | Purpose |
|---|---|
| `.venv` | Python virtual environment |
| `Config` | Configuration files |
| `Logs` | Collected event logs |
| `Reports` | Generated analysis and validation reports |
| `Rules` | Detection rule storage |
| `Scripts` | Supporting scripts |
| `Tools` | External security utilities |

The Sysmon installation files and Hayabusa executable were maintained under the `Tools` directory.

This organization separates project configuration and development files from external utilities and generated data, making the environment easier to maintain as implementation progresses.

---

# 3. Sysmon Installation and Configuration

## 3.1 Installation

System Monitor (Sysmon), a Windows system monitoring utility from Microsoft Sysinternals, was selected to collect endpoint telemetry required for the initial detection scenarios.

The installed version is:

**Sysmon Version 15.22**

The Sysmon executable was stored within the project tools directory:

```text
WinDetect-Lab\Tools\Sysmon\Sysmon\
```

The installed executable was identified as:

```text
Sysmon64.exe
```

The Sysmon service was installed and subsequently verified to be running.

## 3.2 Configuration File

A custom Sysmon configuration file was created:

```text
WinDetect-Lab\Config\sysmon-config.xml
```

The configuration was designed to collect process creation and network connection telemetry.

The current configuration is:

```xml
<Sysmon schemaversion="4.91">
  <HashAlgorithms>SHA256</HashAlgorithms>
  <EventFiltering>
    <ProcessCreate onmatch="exclude" />
    <NetworkConnect onmatch="exclude" />
  </EventFiltering>
</Sysmon>
```

### Configuration Details

| Setting | Configuration |
|---|---|
| Schema Version | 4.91 |
| Hash Algorithm | SHA256 |
| Process Creation | Enabled |
| Network Connection | Enabled |
| ProcessCreate Filtering | Empty exclusion rule |
| NetworkConnect Filtering | Empty exclusion rule |

The empty exclusion rules do not define specific exclusions. Consequently, the selected event types are collected without additional filtering conditions from these rules.

## 3.3 Configuration Validation

The Sysmon configuration schema was inspected using the Sysmon configuration utility.

The configuration was then applied to the installed Sysmon service.

The validation process confirmed that:

- The configuration file was accepted.
- The schema was recognized.
- The configuration update completed successfully.
- The Sysmon service was running after configuration.

## 3.4 Event Collection Verification

The Sysmon Operational event channel was inspected to confirm that telemetry was being recorded.

The following event types were observed:

| Event ID | Event Name | Purpose |
|---|---|---|
| 1 | Process Creation | Records process creation activity. |
| 3 | Network Connection | Records network connection activity. |

The Sysmon Operational channel was also checked for recorded events. An event count of 5,147 was observed during one of the initial checks.

This confirmed that Sysmon was actively recording endpoint telemetry at that stage.

The observed event count represents the state of the log at the time of inspection and may change as additional system activity is recorded.

---

# 4. Windows Security Audit Policy Configuration

## 4.1 Audit Policy Preparation

In addition to Sysmon telemetry, selected Windows Security Audit events are required for the planned scheduled task creation scenario.

The Windows audit policy was inspected to identify the current configuration of the relevant audit category.

The following subcategory was initially found to have auditing disabled:

**Other Object Access Events**

## 4.2 Audit Policy Modification

The audit policy was updated through an elevated PowerShell session using:

```powershell
auditpol /set /subcategory:"Other Object Access Events" /success:enable
```

The command completed successfully.

This configuration enables successful auditing for the selected subcategory.

## 4.3 Verification Status

The policy modification was confirmed by the command execution result.

However, the generation and collection of Windows Security Event ID 4698 have not yet been independently verified.

Event ID 4698 is associated with scheduled task creation and will be checked during the implementation of the corresponding test scenario.

Therefore, enabling the audit policy is considered completed, while verification of the required event collection remains pending.

---

# 5. Python Development Environment

## 5.1 Python Installation

Python was installed to support the development of the project's validation and automation components.

The installed Python version is:

**Python 3.12**

The Python environment is used for developing the validation runner, processing detection output, calculating evaluation metrics, and generating structured reports.

## 5.2 Virtual Environment

A project-specific Python virtual environment was created inside the workspace:

```text
WinDetect-Lab\.venv
```

The virtual environment was activated before installing project development dependencies.

This provides a separate package environment for the project and reduces dependency conflicts with other Python installations.

## 5.3 Pytest Installation

Pytest was installed as the testing framework for future automated tests of the Python components.

The installation was checked using:

```powershell
python -m pytest --version
```

The command returned the installed Pytest version, confirming that the package was available in the active Python environment.

The actual automated test suite has not yet been implemented.

## 5.4 Git Installation

Git was installed to support source code version control and repository development.

It will be used to track implementation changes and maintain the project's source code history.

---

# 6. Hayabusa Installation and Initial Validation

## 6.1 Tool Selection

Hayabusa was selected as the Windows event log analysis component of the project.

It is intended to analyze collected Windows event logs and execute compatible detection rules against the recorded endpoint activity.

Hayabusa acts as the analysis backend. The planned Python validation runner will coordinate experiments, process detection output, and evaluate the results rather than replacing Hayabusa's analysis functionality.

## 6.2 Installation

The installed Hayabusa release is:

**Hayabusa Version 4.4.0**

The executable was stored under:

```text
WinDetect-Lab\Tools\Hayabusa\
```

The executable filename is:

```text
hayabusa-4.4.0-win-x64.exe
```

The tool's command-line help was accessed successfully, confirming that the executable could be launched.

## 6.3 Initial Log Inspection

An initial inspection was performed using Hayabusa's live analysis metrics command:

```powershell
.\hayabusa-4.4.0-win-x64.exe log-metrics --live-analysis
```

The command completed successfully and returned metadata about the available Sysmon EVTX log.

The inspected log was:

```text
Microsoft-Windows-Sysmon%4Operational.evtx
```

### Observed Log Information

| Property | Observed Value |
|---|---|
| Log File | Microsoft-Windows-Sysmon%4Operational.evtx |
| Computer | WIN11-LAB |
| Provider | Sysmon |
| Event Count | 5,154 |
| File Size | 5.1 MiB |
| Processing Time | 0.118 seconds |

Hayabusa successfully identified and processed the log metadata, including the event count, provider, computer name, and file size.

## 6.4 Initial Validation Result

The successful execution confirmed that:

- Hayabusa could be launched from the project tools directory.
- The tool could access and inspect the Sysmon EVTX log.
- The log metadata could be parsed successfully.
- The expected Sysmon provider and event log information were recognized.

This stage represents initial log parsing validation only.

It does not yet confirm successful execution of the intended detection rules, Sigma rule compatibility, or detection accuracy.

---

# 7. Scope and Documentation Notes

This documentation records the actual environment preparation and initial tool validation completed to date.

The project remains under development. Installation and initial parsing results should not be interpreted as completed detection validation.

Detection performance metrics, false-positive and false-negative measurements, and conclusions about rule effectiveness will only be documented after the corresponding test scenarios and validation procedures have been implemented and executed.

All experiments are intended to take place within the controlled virtual lab environment. Raw event logs, virtual machine images, downloaded binaries, credentials, and other sensitive environment data should be reviewed and excluded from public repository uploads where appropriate.
