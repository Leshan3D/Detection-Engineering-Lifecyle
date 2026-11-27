# Volt Typhoon LOLBin detections

This project preserves the three published Sigma rules and the complete Wazuh XML rule group from the [original article](https://leshan3d.github.io/Leshan3d-github.io/posts/volt-typhoon-lolbin-detection-engineering/). They are a baseline, not a claim that these behaviors uniquely identify an actor. The behaviors are associated with published Volt Typhoon reporting; an alert on one does **not** establish Volt Typhoon attribution.

## Lab and telemetry

As documented in the article, the lab used a Windows 11 Pro VM with Sysmon process-creation telemetry (Event ID 1) and network telemetry. A Wazuh agent sent endpoint events to a single-node, Dockerized Wazuh deployment; custom PCRE2 rules were placed in `local_rules.xml`. OpenSearch Dashboards provided the SIEM views used to inspect events and alerts. The article describes emulation of the scheduled-task and netsh command lines; the NTDSutil IFM command was emulated with PowerShell `Write-Output`, not run as a genuine extraction on a Domain Controller.

## Rule index

| Behavior | Wazuh ID | Sigma implementation | Wazuh implementation |
|---|---:|---|---|
| Netsh port forwarding | 100202 | [netsh-portproxy-c2-tunneling.yml](sigma/netsh-portproxy-c2-tunneling.yml) | [local_rules.xml](wazuh/local_rules.xml) |
| Scheduled-task creation with a suspicious action | 100203 | [scheduled-task-suspicious-action.yml](sigma/scheduled-task-suspicious-action.yml) | [local_rules.xml](wazuh/local_rules.xml) |
| NTDSutil IFM activity | 100204 | [ntdsutil-ifm-staging.yml](sigma/ntdsutil-ifm-staging.yml) | [local_rules.xml](wazuh/local_rules.xml) |

The two rule formats are related but not identical; see the [validation record](validation.md) for the published logic, tuning notes, and limits of the available firing evidence.

## Attribution and license

The imported rule text is authored by **Prince Leshan** and reproduced from the [article](https://leshan3d.github.io/Leshan3d-github.io/posts/volt-typhoon-lolbin-detection-engineering/), which states that the post is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). This repository preserves the published rule blocks as a baseline; changes should be added as later commits rather than rewriting that baseline.
