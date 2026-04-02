# OkAudit Claude Skills

Claude-ready IT audit capabilities organized as a virtual audit team.

OkAudit Claude Skills packages the practical working parts of an IT audit function into reusable specialist skills. Instead of starting every engagement from a blank page, auditors and security practitioners can work from a structured library of playbooks, evidence-review workflows, control-testing helpers, and reporting-oriented skills.

This repository covers **9 specialist audit roles** and **36 Claude-ready skills** across identity, compliance, application security, logging, network security, privacy, vendor risk, hardware and physical controls, and lead auditor workflows.

## Why It Matters

Traditional IT audits are often slowed down by fragmented evidence collection, inconsistent review quality, static checklists, and too much repeated setup work.

OkAudit Claude Skills is designed to help teams:

- structure audit planning more consistently
- improve evidence review and control analysis
- standardize audit workflows across multiple domains
- move faster from fieldwork to defensible reporting
- operationalize reusable audit methods inside Claude

This is not a generic prompt pack. It is a practitioner-built library intended to reflect how real audit and assurance work gets done.

## The Virtual Audit Team

Skills are grouped by audit role:

- `lead-it-auditor`
- `identity-access`
- `compliance-controls`
- `application-security`
- `log-monitoring`
- `network-security`
- `data-privacy`
- `hardware-physical`
- `vendor-risk`

Across those roles, the library supports work spanning:

- planning and scoping
- evidence collection and review
- control testing
- risk analysis
- issue identification
- reporting and executive communication

## What Each Skill Includes

Each skill folder is Claude-upload-ready and contains:

- `SKILL.md`
- `skill.yaml`
- `main.py`
- `README.md`
- optional `sample_input/`

## Framework-Aware Coverage

The broader OkAudit library is designed around practical control and assurance work across common frameworks and obligations, including:

- SOC 2
- ISO 27001
- PCI-DSS
- NIST
- GDPR

The emphasis is not on abstract framework mapping alone, but on usable workflows that help practitioners test, interpret, and report on control effectiveness.

## Who This Is For

This repository is especially useful for:

- IT audit teams
- internal audit functions
- GRC practitioners
- security consultants
- compliance leaders
- security program owners
- teams building more repeatable assurance workflows

## Practitioner Positioning

OkAudit Claude Skills is intentionally positioned around audit practice, not just automation:

- risk-based rather than checklist-only
- oriented toward evidence quality and defensible conclusions
- useful across planning, fieldwork, analysis, and reporting
- grounded in real audit domains rather than generic AI prompts

If the source repository is the build system for the skill library, this repository is the distribution layer for practitioners who want skills that are ready to use.

## How To Use

1. Open the audit role folder that matches the engagement.
2. Choose the specific skill you want to use.
3. Zip that single skill folder.
4. Upload the zip to Claude.

## Suggested Starting Points

If you are exploring the repository for the first time, start with:

- `lead-it-auditor/lead-it-auditor-playbook`
- `identity-access/access-review`
- `identity-access/sod-analyzer`
- `vendor-risk/contract-checker`
- `network-security/network-config-reviewer`
- `data-privacy/data-privacy-playbook`

## Repository Positioning

This is the Claude distribution repository for OkAudit.

- The source development repository is where skills are built, tested, and evolved.
- This repository is where they are packaged for direct Claude use.

Source repository:

- **OkAudit Core**: https://github.com/maxwellokumu/OkAudit

## Notes

- Skills are packaged individually so they can be zipped and uploaded one at a time.
- Role-based grouping is preserved to make the library easier to browse.
- The focus is disciplined audit execution rather than flashy automation.
