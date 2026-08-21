# Contributing

Base Ansible role for a Nexcess "server" — the common baseline every Nexcess playbook
applies first.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for verification commands — not repeated here.

## Opening a PR

Use this repo's PR template — link the ticket (Jira/Linear/an issue) and describe how the
change was verified.

## Before you open a PR

- [ ] Ran `ansible-playbook --syntax-check` against a playbook that includes this role
- [ ] Ran `ansible-lint .`, if installed locally
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes how the role is configured or run
