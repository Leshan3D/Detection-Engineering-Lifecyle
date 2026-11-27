# Validation record

## Scope

This is a syntax and evidence record for the published baseline imported on **2026-11-27** from Sections 4.1 and 4.2 of the [original article](https://leshan3d.github.io/Leshan3d-github.io/posts/volt-typhoon-lolbin-detection-engineering/). The rule blocks are preserved as published. Parsing is a syntax check; it is not a test of rule behavior, Wazuh parent-rule compatibility, telemetry coverage, or production false-positive rates.

## Logic and tuning described by the source

- **100202 — netsh port forwarding.** Sigma requires a Windows process image ending in PowerShell, cmd, or netsh, plus `portproxy`, `add`, and `v4tov4` in the command line. Its iteration note says the Sigma draft was tightened to require `add`, excluding read-only `netsh interface portproxy show all` activity. The Wazuh regex instead requires the ordered text `netsh.*interface.*portproxy.*add.*v4tov4`; it is not an identical translation of the Sigma image-and-command selections.
- **100203 — scheduled-task creation with suspicious action.** The Sigma block looks for a listed process image, `/create` and `/tn`, suspicious command-line text, and excludes named vendor-task strings using `filter_legit_vendor`. The article's tuning note says it was narrowed from generic `/create` + `/tn` matching and replaced a broad SYSTEM-context exclusion with named vendor-task filtering. The published Sigma has two identical `CommandLine|contains` keys under `selection_suspicious_tr`; this import preserves that source text, and duplicate-key parser behavior means syntax acceptance alone does not establish the intended Sigma semantics. The Wazuh regex requires `schtasks`, `/create`, `/tn`, `/tr`, and one of the listed suspicious strings. **The vendor exclusion is in the Sigma rule only; it is not present in the Wazuh XML rule.**
- **100204 — NTDSutil IFM.** Sigma requires an image ending in PowerShell, cmd, or ntdsutil and the phrases `activate instance ntds`, `ifm`, and `create full`. Wazuh uses a command-line regex that accepts either `ac i ntds` with whitespace or the full `activate instance ntds` form, followed by `ifm` and `create full`; it does not apply Sigma's image selection. The published rules are unchanged.

The article also warns that Wazuh's `if_sid 61603` assumes the local ruleset maps that ID to the Sysmon/process-creation base rule; this must be checked in the deployment where the rule is used.

## What the article supports about firing

- **100202:** The article documents the emulated netsh command and shows a corresponding process event in its OpenSearch walkthrough. The displayed event contains the `netsh interface portproxy add v4tov4` command line. The article does not provide the raw alert record or show a visible Wazuh rule ID for that event, so this establishes event visibility, not independently verifiable firing of rule 100202.
- **100203:** The article describes the `VaultMaintenance` scheduled-task emulation and says the persistence view finds its creation. The screenshots show scheduled-task activity, but the expanded command shown is `/delete /tn VaultMaintenance /f`; no raw alert record or visible 100203 rule ID is provided. The available material therefore does not establish that rule 100203 fired on the creation event.
- **100204:** Unverified for the original lab run. I retired the lab before confirming whether Wazuh rule 100204 fired during the NTDSutil test. I no longer have access to that run’s telemetry.

## Checks in this repository

YAML/XML parsing and relative Markdown-link checks are syntax and repository-integrity checks only. Runtime validation requires separate evidence from the target Sigma/Wazuh versions and relevant telemetry. No test alert, runtime result, or enterprise false-positive rate is claimed here.
