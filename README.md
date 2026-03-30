# OkAudit Claude Skills

Claude-upload-ready IT audit skills organized as a virtual audit function.

This repository packages practical audit playbooks and specialist skills across identity, compliance, application security, network security, privacy, logging, vendor risk, and physical controls. The goal is not generic automation for its own sake. The goal is to make disciplined audit thinking faster, more consistent, and easier to operationalize.

## Why This Repository Exists

Most security and compliance tooling is built for engineers first. Audit teams still spend too much time translating control objectives into evidence requests, test procedures, analysis workflows, and reporting language.

This repository packages those activities into focused Claude-ready skills so an auditor, consultant, GRC lead, or security practitioner can work from reusable structures instead of starting from a blank page each time.

## What You Will Find Here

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

Each skill folder is Claude-upload-ready and contains:

- `SKILL.md`
- `skill.yaml`
- `main.py`
- `README.md`
- optional `sample_input/`

## Practitioner Positioning

This repository is designed to reflect the work of a serious audit practitioner:

- risk-based rather than checklist-only
- oriented toward evidence quality and defensible conclusions
- useful across planning, fieldwork, analysis, and reporting
- grounded in real audit domains rather than generic AI prompts

If the source repository is the build system for the skill library, this repository is the curated distribution layer for practitioners who want skills that are ready to use.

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

## Intended Audience

This repository is especially useful for:

- IT auditors
- security consultants
- GRC practitioners
- internal audit teams
- compliance leaders
- security program owners who need better audit structure

## Notes

- Skills are packaged individually so they can be zipped and uploaded one at a time.
- Role-based grouping is preserved to make the library easier to browse.
- The focus is audit utility, not flashy automation.
