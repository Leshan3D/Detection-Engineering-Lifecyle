# Detection Engineering Lifecyle

A project-based portfolio documenting detection hypotheses, Sigma and Wazuh rules, tuning decisions, and the evidence available to validate them. Start with the project summaries, or open the rule files directly.

## Project index

### [Volt Typhoon LOLBin detections](projects/volt-typhoon/README.md)

A published Windows-lab detection project, imported verbatim as a baseline on **2026-11-27**.

- [Project overview and rule comparison](projects/volt-typhoon/README.md)
- Sigma: [netsh port forwarding](projects/volt-typhoon/sigma/netsh-portproxy-c2-tunneling.yml) · [suspicious scheduled task](projects/volt-typhoon/sigma/scheduled-task-suspicious-action.yml) · [NTDSutil IFM](projects/volt-typhoon/sigma/ntdsutil-ifm-staging.yml)
- [Wazuh rules](projects/volt-typhoon/wazuh/local_rules.xml) · [validation record](projects/volt-typhoon/validation.md)
- [Original article](https://leshan3d.github.io/Leshan3d-github.io/posts/volt-typhoon-lolbin-detection-engineering/)

The imported rules retain their original author attribution, **Prince Leshan**, and are reproduced from the article, which is [licensed CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Future projects will record the detection hypothesis, required telemetry, rule logic, tuning decisions, and the test evidence actually available—keeping syntax checks distinct from runtime validation and production effectiveness.
