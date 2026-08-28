# 04 — Installation & Communication Verification

[← Back to main README](../README.md)

## Objective

Verify that the Wazuh deployment and endpoint integration are functioning correctly.

## Overview

After deploying the Wazuh server and configuring the Wazuh Agent on the Ubuntu endpoint, the next step was to verify that the components were operating correctly and communicating with each other.

## Verification Areas

- Wazuh Manager availability
- Wazuh Agent service status
- Agent registration and connectivity
- Security event/telemetry collection
- Endpoint visibility in the Wazuh dashboard

## Verification Workflow

```text
Wazuh Manager
      ↓
Wazuh Agent
      ↓
Agent Communication
      ↓
Security Events
      ↓
Wazuh Dashboard
```

## Wazuh Manager Verification

The Wazuh Manager environment was checked to confirm that the server was operational.

## Agent Verification

The Wazuh Agent service on the Ubuntu endpoint was checked to confirm that the service was running correctly:

```bash
sudo systemctl status wazuh-agent
```

## Agent Connectivity

The Ubuntu endpoint's network configuration was reviewed, and connectivity to the Wazuh Manager was confirmed (including troubleshooting steps where network commands were used to verify reachability). The endpoint was then verified from the Wazuh environment to confirm that the agent was actively communicating with the Wazuh Manager.

## Event Collection

Security events generated on the monitored endpoint were checked to verify that telemetry was being received by the Wazuh platform.

## Result

**Verification Status: Successful**

The Wazuh environment was prepared for security-event generation, monitoring, and investigation.

**Next stage:** [05 — Attack Simulation](./05-attack-simulation.md) — a controlled SSH attack simulation designed to generate authentication-related security events for detection and investigation.

## Evidence Screenshots

| | |
|---|---|
| ![Agent Active in Wazuh](../screenshots/03-verification-01-agent-active-in-wazuh.png) Agent Active in Wazuh | ![Ubuntu Network Configuration](../screenshots/03-verification-02-ubuntu-network-configuration.png) Ubuntu Network Configuration |
| ![Manager Connectivity](../screenshots/03-verification-03-manager-connectivity-ping.png) Manager Connectivity (Ping) | ![Network Command Troubleshooting](../screenshots/03-verification-04-network-command-troubleshooting.png) Network Command Troubleshooting |
