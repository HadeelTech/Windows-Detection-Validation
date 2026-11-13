# A Windows Detection Engineering and Rule Evaluation Project.

## Overview

Windows Detection Validation is a hands-on cybersecurity project that explores how Windows endpoint activity can be monitored, analyzed, and evaluated using detection rules.

The project combines Sysmon telemetry, Hayabusa log analysis, and a Python-based validation runner to test detection logic against controlled Windows activity.

## Key Features

- Windows endpoint telemetry collection using Sysmon.
- Windows Event Log analysis with Hayabusa.
- Detection rule testing and validation.
- Controlled test scenarios for selected Windows activities.
- Evaluation of detection results, including false positives and false negatives.
- Python-based automation for test execution and reporting.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Windows 11 | Test environment |
| VirtualBox | Virtualization |
| Sysmon | Endpoint monitoring |
| Hayabusa | Log analysis and rule execution |
| Sigma | Detection rule format |
| Python | Validation automation |
| Pytest | Automated testing |

## Workflow

```text
Windows Activity
       ↓
Sysmon & Security Logs
       ↓
EVTX Log Collection
       ↓
Hayabusa Analysis
       ↓
Detection Results
       ↓
Python Validation
       ↓
Evaluation & Reports
```

## Project Status

**In Development**

- [x] Windows lab environment setup
- [x] Sysmon installation and configuration
- [x] Python development environment setup
- [x] Hayabusa installation and initial log parsing
- [ ] Detection scenario implementation
- [ ] Detection rule validation
- [ ] Python validation runner
- [ ] Automated evaluation and reporting

## Scope

This project focuses on controlled Windows detection experiments and rule evaluation. It is not intended to replace enterprise SIEM or EDR platforms.

All testing is conducted in an authorized virtual lab environment.
