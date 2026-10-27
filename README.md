# Procedures and Playbooks Library

A browser-oriented library for documenting, editing, exporting, and generating reusable procedures or decision-tree playbooks. The repository contains a UI, JSON templates, and JavaScript generator code.

## Repository map

| Path | Purpose |
|---|---|
| [index.html](index.html) | Main browser interface |
| [playbook_template.json](playbook_template.json) | JSON Schema-style definition for a decision-tree playbook |
| [library_export_template.json](library_export_template.json) | JSON Schema-style definition for exporting library data, anomalies, actions, playbooks, and version metadata |
| [playbook_generator.js](playbook_generator.js) | Main playbook generator implementation |
| [playbook_generator_stub.js](playbook_generator_stub.js) | Stub or alternate generator scaffold; compare behavior before treating it as interchangeable |

## Core data concepts

The current playbook template defines a playbook with:
- a stable `id`, human-readable `label`, and integer `version`;
- a root node ID and a map of nodes;
- node IDs, versions, instruction text, and branching options;
- option labels and a `next` node ID, with an empty next value representing a terminal branch.

The export template describes a versioned library export containing anomalies, actions, and playbooks. Keep the playbook definition, an individual execution/run, and the exported library snapshot conceptually distinct.

## Design rules

- Validate that the declared root exists and every non-terminal `next` reference resolves to a node.
- Detect unreachable nodes, cycles, duplicate IDs, and invalid terminal branches.
- Distinguish schema validity from procedural safety or correctness.
- Version the schema and export format separately from individual playbook revisions.
- Preserve an immutable execution/audit record when a playbook is used; do not rewrite past executions when the template changes.
- Treat severity, confidence, and risk as explicitly defined domain values, not arbitrary strings or implied guarantees.
- Use reviewed human authorization for consequential actions; a decision-tree path is not by itself proof that an action is appropriate.
- Avoid embedding secrets or unnecessary sensitive personal data in templates or exports.

## Related projects

- [Data-Types-and-Templates-Library](https://github.com/bradgeigermanager-sketch/Data-Types-and-Templates-Library) — candidate home for shared reusable field and template definitions.
- [Forms-and-Templates-Library](https://github.com/bradgeigermanager-sketch/Forms-and-Templates-Library) — form-oriented artifacts.
- [Policies-and-Procedures-Library](https://github.com/bradgeigermanager-sketch/Policies-and-Procedures-Library) — candidate policy and procedure source library.
- [Continuous-Quality-Improvement-Knowledge-Portal](https://github.com/bradgeigermanager-sketch/Continuous-Quality-Improvement-Knowledge-Portal) — potential governance, review, and improvement workflows.

These are proposed organizational links, not declared runtime dependencies.

## Roadmap

- [ ] Confirm whether `playbook_generator.js` and `playbook_generator_stub.js` have distinct intended roles.
- [ ] Validate both JSON templates against JSON Schema Draft 2020-12 using a real validator.
- [ ] Add example playbooks and valid/invalid fixture files.
- [ ] Add graph-integrity validation for root, branch targets, cycles, and unreachable nodes.
- [ ] Add automated tests for generator output and import/export round trips.
- [ ] Document browser storage, export/import, and data-loss behavior.
- [ ] Standardize schema IDs, versioning, and migration rules.
- [ ] Add a concise user guide and an explicit status label for draft, reviewed, and retired playbooks.

## Current status

This README describes the files visible in the repository and the next verification steps. The presence of a schema-like JSON file does not by itself establish that it has been validated, and the presence of a UI or generator does not establish production readiness.