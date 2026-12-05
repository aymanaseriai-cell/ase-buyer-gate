---
name: "Buyer Gate Agent Handoff"
slug: "buyer-gate-agent-handoff"
description: "Try Buyer Gate offline with Python 3 on the bundled synthetic handoff only. Distinguish complete evidence, missing evidence, and an invalid sample policy pin."
verification: "listed"
source: "https://github.com/aymanaseriai-cell/agent-economy-os-2047"
category: "Code Quality & Review"
framework: "Codex"
tool_ecosystem:
  github_repo: "aymanaseriai-cell/agent-economy-os-2047"
---

# Buyer Gate Agent Handoff

Use this skill to evaluate Buyer Gate’s free v0.1.0 technical beta on its bundled synthetic handoff, not to check a real delivery or prove that tests ran. Buyer Gate compares a policy against selected files with Python 3 and no dependency install. The receiving team chooses the rules and supplies a SHA-256 digest obtained separately from the agent producing the files. A digest calculated from whatever the producer hands over is not an independent policy pin. The CLI returns JSON and reports whether the policy pin matched before checking each declared requirement. The useful comparison is between the evidence the buyer actually asked for and the evidence found locally. This skill explains how to run the published free technical beta; it is not a hosted API, a payment workflow, or a certification of the handoff.

## Installation

Review this file before installing. From the catalog checkout, copy this directory to the receiving project's `.agents/skills/buyer-gate-agent-handoff/` directory; the directory should contain this `SKILL.md`. In the local copy only, set the `name` frontmatter field to `buyer-gate-agent-handoff` to match the Codex skill directory. Restart the agent session if it does not discover newly installed skills. Installation adds instructions only; it does not install Python, download Buyer Gate, or grant shell or network access.

## Run the synthetic smoke test

Use [the free technical beta](https://github.com/aymanaseriai-cell/agent-economy-os-2047/releases/tag/v0.1.0). With the operator's permission, obtain the [pinned source archive](https://codeload.github.com/aymanaseriai-cell/agent-economy-os-2047/zip/9fea44ad5b3a213a2a3f0ee1de688e2411d3cf0f), extract it in a scratch directory, and review `buyer-gate/check.py` before execution. From the extracted source root, use only the bundled synthetic files:

```sh
python3 buyer-gate/check.py examples/buyer-gate/policy.json \
  --policy-sha256 c5975a5a7d21fc9cfa78412e43452abd8c8c5012c2c36bdd996843a0569d675b \
  --root examples/buyer-gate
```

The sample should exit 0, with `policy_pin_matched: true`, `local_checks_passed: true`, and three checks. The digest is only for this sample. The published v0.1.0 beta is limited to the bundled synthetic example. Do not substitute customer or untrusted files or use it for release acceptance. If saving a report, use an unused output filename. Exit 1 with an unmatched pin is a setup failure, not a review of the artifact; exit 1 with a matched pin requires reading the check results or errors. A missing, unreadable, or inconsistent report is not a pass. Do not claim buyer identity or authority, execution, freshness, independent provenance, payment, or buyer approval from this local result. Do not upload files, publish reports, or request credentials.

[Free trial and limitations](https://github.com/aymanaseriai-cell/agent-economy-os-2047/issues/112#try-buyer-gate-locally-with-a-coding-agent-free). [Optional feedback](https://github.com/aymanaseriai-cell/agent-economy-os-2047/issues/112#optional-compare-with-your-checklist-and-report-the-result): report a first or repeat synthetic run, setup time, and discovery channel, without sharing files or logs.
