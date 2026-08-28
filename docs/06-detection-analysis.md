# 06 — Wazuh Detection & SOC Analysis

[← Back to main README](../README.md)

## Objective

Analyze the security telemetry generated during the attack simulation.

## Overview

Following the controlled SSH attack simulation, the generated security events were analyzed using Wazuh. This stage demonstrates the core SOC workflow of detecting, triaging, and investigating suspicious authentication activity.

## Investigation Areas

- Wazuh alerts and alert dashboard
- Authentication events (failed and accepted)
- Source IP information
- Event timestamps
- Detection severity and detection rules (including rule 5712)
- Alert correlation and rule/search filtering
- Investigation findings

## Detection Workflow

```text
SSH Attack Simulation
        ↓
Failed Authentication Events
        ↓
Wazuh Agent
        ↓
Wazuh Manager
        ↓
Detection Rule
        ↓
Security Alert
        ↓
SOC Investigation
```

## Detection

Wazuh received the authentication events generated during the SSH simulation and generated security alerts based on the observed activity, visible on the alert dashboard.

## Alert Analysis

The alert was reviewed to understand:

- Source information
- Destination endpoint
- Authentication activity (failed and accepted password events)
- Event timestamp
- Detection severity
- Detection rule (rule 5712 — SSH brute-force related group)
- Relevant log information (full SSH failed-password log, sudo event analysis)

## Investigation

The activity was analyzed to determine whether the authentication failures represented suspicious behavior. Repeated failed authentication attempts were treated as suspicious activity within the controlled lab environment. Rule and search filters were used to isolate the relevant agent and rule activity, and both the brute-force alert and the eventual accepted-password event were investigated in detail.

## Findings

The investigation demonstrated how endpoint authentication telemetry can be collected and correlated by a SIEM platform to identify potentially malicious activity.

## SOC Analyst Perspective

The investigation followed a simplified workflow:

1. Identify the alert
2. Review event details
3. Examine authentication activity
4. Determine the nature of the activity
5. Document findings
6. Recommend appropriate response actions

## Result

The Wazuh environment successfully provided visibility into the simulated SSH authentication activity.

**Next stage:** [07 — Incident Response](./07-incident-response.md) — the findings from this investigation were documented as an incident-response report.

## Evidence Screenshots

| | |
|---|---|
| ![Alert Dashboard Overview](../screenshots/05-detection-analysis-01-alert-dashboard-overview.png) Alert Dashboard Overview | ![SSH Authentication Event](../screenshots/05-detection-analysis-02-ssh-authentication-event.png) SSH Authentication Event |
| ![Brute-Force Alert](../screenshots/05-detection-analysis-03-brute-force-alert.png) Brute-Force Alert | ![Agent Rule Search](../screenshots/05-detection-analysis-04-agent-rule-search.png) Agent Rule Search |
| ![Sudo Event Analysis](../screenshots/05-detection-analysis-05-sudo-event-analysis.png) Sudo Event Analysis | ![Rule Filter Analysis](../screenshots/05-detection-analysis-06-rule-filter-analysis.png) Rule Filter Analysis |
| ![Rule Filter Results](../screenshots/05-detection-analysis-07-rule-filter-results.png) Rule Filter Results | ![Failed Password Event](../screenshots/05-detection-analysis-08-failed-password-event.png) Failed Password Event |
| ![Rule 5712 Brute-Force Details](../screenshots/05-detection-analysis-09-rule-5712-brute-force-details.png) Rule 5712 Brute-Force Details | ![SSH Failed Password Full Log](../screenshots/05-detection-analysis-10-ssh-failed-password-full-log.png) SSH Failed Password Full Log |
| ![Rule 5712 Groups](../screenshots/05-detection-analysis-11-rule-5712-groups.png) Rule 5712 Groups | ![Accepted Password Event](../screenshots/05-detection-analysis-12-accepted-password-event.png) Accepted Password Event |
| ![Accepted Password Investigation](../screenshots/05-detection-analysis-13-accepted-password-investigation.png) Accepted Password Investigation | ![Wazuh Alert Investigation](../screenshots/05-detection-analysis-14-wazuh-alert-investigation.png) Wazuh Alert Investigation |
| ![Brute-Force Alert Investigation](../screenshots/05-detection-analysis-15-brute-force-alert-investigation.png) Brute-Force Alert Investigation | |
