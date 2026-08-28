# 03 — Wazuh Agent Setup

[← Back to main README](../README.md)

## Objective

Configure a Linux endpoint as a Wazuh-monitored endpoint and establish communication with the Wazuh Manager.

## Overview

The Wazuh Agent was configured on the Ubuntu endpoint to collect security-related telemetry and forward events to the Wazuh Manager for centralized monitoring and analysis.

## Lab Environment

| Component      | Role                              |
| --------------- | ---------------------------------- |
| Ubuntu          | Monitored endpoint                 |
| Wazuh Agent     | Endpoint telemetry collection      |
| Wazuh Manager   | Centralized security monitoring    |
| VirtualBox      | Virtualization platform            |

## Activities

- Agent management console review and package selection
- Wazuh Manager address configuration
- Agent installation and service startup
- Agent registration and connectivity verification

## Agent Installation

The Wazuh Agent package was selected from the Wazuh agents-management console, and the agent configuration was updated with the Wazuh Manager address required for communication.

The Wazuh Agent was installed on the Ubuntu endpoint using the generated installation command, and the agent service was started and checked to confirm that it was running correctly:

```bash
sudo systemctl status wazuh-agent
```

## Communication Verification

After starting the agent, communication with the Wazuh Manager was verified through the Wazuh management interface. The endpoint appeared as an enrolled/connected agent in the Wazuh environment.

## Result

**Status: Successful**

The Ubuntu endpoint was successfully configured with the Wazuh Agent and prepared for security-event monitoring.

**Next step:** [04 — Verification](./04-verification.md) — verify the complete Wazuh installation and confirm that security events from the endpoint are being received and processed by the Wazuh Manager.

## Skills Demonstrated

- Linux administration
- Wazuh Agent configuration
- SIEM endpoint onboarding
- Service management
- Security telemetry collection
- Endpoint monitoring

## Evidence Screenshots

| | |
|---|---|
| ![Agents Management](../screenshots/02-agent-setup-01-agents-management.png) Agents Management Console | ![Agent Package Selection](../screenshots/02-agent-setup-01-agent-package-selection.png) Agent Package Selection |
| ![Agent Package Selection 2](../screenshots/02-agent-setup-02-agent-package-selection.png) Agent Package Selection (continued) | ![Agent Server Configuration](../screenshots/02-agent-setup-02-agent-server-configuration.png) Agent Server Configuration |
| ![Agent Server Configuration 2](../screenshots/02-agent-setup-03-agent-server-configuration.png) Agent Server Configuration (continued) | ![Agent Installation Command](../screenshots/02-agent-setup-03-agent-installation-command.png) Agent Installation Command |
| ![Agent Install Command](../screenshots/02-agent-setup-04-agent-install-command.png) Agent Install Command | ![Agent Install Terminal](../screenshots/02-agent-setup-05-agent-install-terminal.png) Agent Install Terminal |
| ![Agent Service Running](../screenshots/02-agent-setup-04-agent-service-running.png) Agent Service Running | ![Agent Active in Wazuh](../screenshots/02-agent-setup-05-agent-active-in-wazuh.png) Agent Active in Wazuh |
