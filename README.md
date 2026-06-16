# Cursor Skills Repository

This repository contains advanced configurations and system instructions designed to enhance code quality, automation, and documentation workflows within the Cursor editor and compatible AI agents utilizing the `skills.sh` ecosystem.

## Architecture and Design

The configurations are structured as modular skills. Each skill defines an explicit persona, a strict behavioral contract, boundaries of operation, and specialized slash-commands (`/`) to prevent context pollution and ensure predictable LLM outputs.

## Available Skills

### BlackBox Documenter & Bug Hunter
A specialized agent designed to analyze legacy, undocumented, or complex source code. It reverse-engineers business logic, generates comprehensive technical documentation (including native Mermaid.js flowcharts), audits the code for edge-case vulnerabilities, and proposes secure refactoring patterns.

* **Directory:** `skills/blackbox-doc-bughunter`
* **Trigger Command:** `/audit-code`

---

## Installation and Deployment

To provision a local project with these capabilities, execute the deployment script via `npx` from the root directory of your target repository.

### GitHub Deployment
```bash
npx skills add Meza-dev/blackbox-doc-bughunter
