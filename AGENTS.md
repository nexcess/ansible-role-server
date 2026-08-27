# ansible-role-server

Base Ansible role that puts every Nexcess-managed server on the same operating-system
baseline before any application-specific role runs.

## Architecture in a paragraph

Every Nexcess playbook applies this role first so hostname, SELinux mode, mount options,
resource limits, kernel tuning, udev rules, `/etc/hosts`, SSH known_hosts, and shell
environment start from one known-good state instead of per-playbook drift. It is a single
Ansible role with one entry point, `tasks/main.yml`, which conditionally includes
`epel-override.yml`, `limits.yml`, `sysctl.yml`, `udev.yml`, and `hosts.yml` based on the
boolean toggles in `defaults/main.yml` (`server_adjust_limits`, `server_set_sysctl_base`,
`server_set_udev_rules`, `hosts_file_included`, and so on). `meta/main.yml` declares four
Galaxy dependencies — `nexcess.firewall`, `nexcess.repo-epel`, `nexcess.repo-remi`, and
`nexcess.kernelcare` — each pulled in only `when` its matching `*_included` variable is
true. This reads as opt-in, but `defaults/main.yml` defaults three of the four toggles to
true (`epel_included`, `remi_included`, `firewall_included` — only `hosts_file_included`
is unrelated to a dependency); only `kernelcare_included` defaults false, and it's also
gated on `nex_env_target != "vagrant"`. A consuming playbook gets EPEL, Remi, and the
firewall role by default unless it explicitly opts out. `defaults/main.yml` and
`vars/main.yml` also hold variables this role's own tasks
never read — `ntp_*` and the `firewall_v4_default_rules`/`firewall_v6_default_rules`
tables — because they're the shared configuration surface for the `nexcess.ntp` and
`nexcess.firewall` roles a playbook runs alongside this one; treat this role's variable
files as the single place those settings live, not as dead config. The `/etc/hosts`
template depends on every host in the play exposing `frontnet_addr`/`backnet_addr`
inventory variables, so it can only build a correct file when run across the full
inventory, not a single host in isolation.

## File map

```
defaults/
  main.yml              # role toggles + tunables: server_*, ntp_*, firewall_included, sysctl/udev/pam tables
handlers/
  main.yml              # only "apply udev rules" — "restart firewall", notified from tasks/main.yml, is defined by the nexcess.firewall dependency, not here
LICENSE
meta/
  main.yml              # galaxy_info + the four conditional dependencies above
README.md
tasks/
  epel-override.yml     # points EPEL at the Nexcess mirror; branches on CentOS 7 vs. Rocky Linux 9 baseurls
  hosts.yml             # renders templates/etc/hosts.j2 to /etc/hosts
  limits.yml            # sets PAM soft/hard limits from server_pam
  main.yml              # entry point: hostname, SELinux, fstab/mount opts, /proc hidepid, unused services, the includes above, SSH known_hosts, bash aliases/history, firewalld teardown, yum update
  sysctl.yml            # always applies server_sysctl and server_extra_sysctl (empty by default); server_sysctl_10g only when server_set_sysctl_10g is true
  udev.yml              # writes server_udev_rules / server_extra_udev_rules, notifies "apply udev rules"
templates/
  etc/
    hosts.j2             # builds /etc/hosts from each play host's frontnet_addr/backnet_addr
    profile.d/
      shell_history.j2   # bash/zsh HISTSIZE/HISTFILE etc. from server_bash_* vars
vars/
  main.yml              # higher-precedence-than-defaults constants: bash history defaults, ntp_timezone, iptables v4/v6 default rule tables
```

## Commands

No CI, lint, or automated test tooling is configured in this repo — there's no
`.travis.yml`, `.github/workflows/`, `.ansible-lint`, `.yamllint`, or `molecule/` scenario
directory. Verify changes manually:

```bash
# Syntax-check against a playbook that includes this role
ansible-playbook --syntax-check <path-to-a-playbook-using-this-role>.yml

# Lint, if ansible-lint is installed locally
ansible-lint .
```

## Conventions

- The role uses legacy Ansible syntax throughout — `include:` rather than
  `include_tasks`/`import_tasks`, `with_items`/`with_dict` rather than `loop`. Match this
  style in new tasks rather than mixing syntaxes; migrate a whole file in one pass if it
  needs modernizing.
- `meta/main.yml`'s `galaxy_info.platforms` lists only EL 6 and 7, but
  `tasks/epel-override.yml` already branches on Rocky Linux 9 — the platform metadata
  hasn't been updated to match. Don't treat `galaxy_info.platforms` as the current
  supported-OS list without checking the tasks that actually branch on
  `ansible_distribution`.
- `meta/main.yml` declares `min_ansible_version: "2.0"`; README.md states "Ansible-playbook
  2.3 or greater" instead. Neither file has been updated to match the other — treat 2.3 as
  the practical floor unless you've confirmed 2.0 actually works.
- Every dependency in `meta/main.yml` is conditional on a variable a consuming playbook
  sets (`firewall_included`, `epel_included`, `remi_included`, `kernelcare_included`), but
  don't read "conditional" as "off by default" — `epel_included`, `remi_included`, and
  `firewall_included` all default to `true` in `defaults/main.yml`; only
  `kernelcare_included` defaults `false`. Adding a new conditional dependency means adding
  both the `meta/main.yml` entry and its `*_included` default in `defaults/main.yml` — one
  without the other leaves the toggle silently inert.

## See also

- [README.md](README.md) — human-facing overview and getting-started pointer.
- `nexcess.firewall`, `nexcess.repo-epel`, `nexcess.repo-remi`, `nexcess.kernelcare` —
  sibling Nexcess roles pulled in as conditional dependencies (see `meta/main.yml`).
