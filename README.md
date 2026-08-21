# Ansible Role: Server

Base Ansible role for a Nexcess "server". Every Nexcess playbook applies it first so a
host starts from one common baseline before any role-specific configuration runs:

- Server update (toggleable)
- Common limit increases (file handles, memory, etc.)
- Kernel tuning (sysctl), udev rules, and mount-option enforcement
- Once `nexcess.repo-epel` has installed EPEL, repoints its mirrorlist/baseurl at Nexcess
  infrastructure instead of the public mirror
- Provides variables consumed by the `nexcess.ntp` and `nexcess.firewall` roles when a
  playbook runs them alongside this one
- **Important** — builds `/etc/hosts` for the entire project inventory, both internal and
  external IPs. It follows the inventory convention of `backnet_addr=xx.xx.xx.xx` and
  `frontnet_addr=yy.yy.yy.yy`, and appends `-int` to the inventory short name for the
  internal entry.

See [AGENTS.md](AGENTS.md) for the full architecture, file map, and available commands.

## Getting started

Add this role to a playbook's `roles:` list; it needs no arguments to run with sane
defaults. Almost everything it does is toggleable — see
[defaults/main.yml](defaults/main.yml) for the full set of overridable variables.

## Requirements

- Ansible-playbook 2.3 or greater.

## Dependencies

Declared in [meta/main.yml](meta/main.yml), each pulled in only when its matching
`*_included` variable is true:

- `nexcess.firewall` (`firewall_included`)
- `nexcess.repo-epel` (`epel_included`)
- `nexcess.repo-remi` (`remi_included`)
- `nexcess.kernelcare` (`kernelcare_included`, and only outside a `vagrant` target)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT
