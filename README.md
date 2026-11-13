### Windows Detection Engineering Lab

WinDetect-Lab is a hands-on Windows detection engineering project focused on collecting endpoint telemetry, analyzing Windows security events, and evaluating detection rules in a controlled virtual environment.

The project aims to build a structured workflow for examining system activity, validating detection logic, and assessing the quality of security event detection.

## Project Objectives

- Collect endpoint telemetry using Sysmon and Windows audit policies.
- Analyze Windows event logs using Hayabusa.
- Develop and test detection rules for selected Windows activity.
- Build Python components to organize test execution and evaluate detection results.
- Generate structured reports to document findings and detection performance.

## Technology Stack

| Technology | Purpose |
|---|---|
| Windows 11 | Lab operating system |
| VirtualBox | Virtualized test environment |
| Sysmon | Endpoint telemetry collection |
| Hayabusa | Windows event log analysis |
| Sigma | Detection rule format |
| Python 3.12 | Automation and evaluation |
| Pytest | Automated testing |
| Git | Version control |

## Project Workflow

The intended workflow is:

1. Generate controlled activity inside the Windows lab.
2. Collect relevant events through Sysmon and Windows audit logs.
3. Preserve and analyze event logs using Hayabusa.
4. Evaluate detection results against expected outcomes.
5. Use Python to organize test cases and calculate evaluation metrics.
6. Produce structured reports documenting the results.

## Current Implementation Status

The project is currently in the environment setup and initial validation stage.

Completed:
- Prepared a Windows 11 virtual machine.
- Installed and configured Sysmon.
- Enabled the required Windows audit policy.
- Prepared the Python development environment.
- Installed Hayabusa and successfully tested initial log metadata parsing.

In Progress:
- Validating selected Windows event scenarios.
- Testing detection rule execution.
- Developing the Python-based evaluation workflow.

## Planned Evaluation Metrics

The evaluation workflow is intended to use:

- True Positives (TP)
- False Positives (FP)
- True Negatives (TN)
- False Negatives (FN)
- Precision
- Recall
- Specificity
- F1-score

Metrics will be reported alongside the underlying counts and test conditions.

## Repository Structure

The repository will contain project source code, configuration templates, detection rules, tests, and documentation.

Local virtual environments, external tool binaries, raw event logs, virtual machine files, and generated sensitive data are excluded from version control.

## Lab Safety and Data Handling

All testing is intended to take place in a controlled virtual environment using systems and resources under the project owner's authorization.

Raw event logs may contain usernames, file paths, IP addresses, and other environment-specific information. Such data must be reviewed and sanitized before sharing.

## Project Status

**Status:** In Development

This repository documents the implementation process and validated project components as development progresses.
