# Ansible Debian Baseline

[![Validate](https://github.com/rafal-k/ansible-debian-baseline/actions/workflows/validate.yml/badge.svg)](https://github.com/rafal-k/ansible-debian-baseline/actions/workflows/validate.yml)

A reusable Debian-family baseline for provisioning Debian and Ubuntu workstations and servers with Ansible. It installs selected packages and can configure DNS through an integrated NetworkManager and systemd-resolved stack.

## Requirements

- A control machine with Ansible installed
- SSH access and sudo privileges
- A non-root `target_user` for desktop applications and group membership

Install Ansible through your operating system packages or an isolated `pipx`
environment. Managed Debian-family hosts need OpenSSH and sudo access. The
playbooks automatically bootstrap `python3` and `python3-apt` before gathering
facts or using Ansible's Debian modules.

## Configure inventory

```bash
cp inventory/hosts.example.yml inventory/hosts.yml
```

Edit the private inventory and set both the SSH login and intended desktop account where appropriate:

```yaml
all:
  children:
    workstations:
      hosts:
        laptop:
          ansible_host: 192.168.1.100
          ansible_user: admin
          target_user: alice
```

`inventory/hosts.yml` and files under `host_vars/` are ignored so machine-specific details are not committed.

## Run

```bash
# Preview; some command-based tasks cannot provide a complete diff
ansible-playbook site.yml --check --diff

# Full setup
ansible-playbook site.yml --ask-become-pass

# Focused runs
ansible-playbook playbooks/packages-only.yml --ask-become-pass
ansible-playbook playbooks/dns-only.yml --ask-become-pass
ansible-playbook site.yml --tags docker,github_cli --ask-become-pass
```

Set `confirm_packages=yes` and `confirm_dns=yes` as extra variables for non-interactive execution. Set `system_update=true` to enable a distribution upgrade.

## Configuration

Defaults live in `inventory/group_vars/all.yml`. Important settings are:

- `target_user`: account receiving desktop files and supplemental groups
- `package_config`: package and application selection
- `manage_dns`: explicit opt-in for managed DNS
- `dns_mode`: `plain`, `opportunistic`, or `strict`
- `system_update`: whether to perform a distribution upgrade

Dictionary overrides replace Ansible dictionaries at their precedence level. A host override should therefore contain the complete required nested structure, or use tags for selective runs.

## Safety notes

- SSH host-key verification is enabled. Add managed hosts to `known_hosts` before running the playbooks.
- DNS changes can interrupt an SSH session. Test DNS playbooks on a console-accessible host first.
- Failed resolution tests trigger an automatic best-effort rollback. Console access is still recommended because a lost SSH transport can prevent Ansible from executing its rescue tasks.
- Third-party applications are enabled by default. Review versions, URLs, and enabled flags before deployment.
- On a fresh target, the bootstrap may install `python3` and `python3-apt` even
  during check mode; these packages are required before Ansible can simulate
  Debian package changes.
- Check mode is useful but cannot fully predict command-driven NetworkManager and installer behavior.

After DNS changes, verify both resolution and routing with `resolvectl status`, `nmcli connection show`, and a normal lookup such as `dig example.com`.

### Managed DNS modes

The DNS role uses NetworkManager for connection settings and systemd-resolved as the resolver backend. `/etc/resolv.conf` is linked to the systemd-resolved stub.

- `plain` disables DNS over TLS.
- `opportunistic` attempts DoT and falls back to ordinary DNS when necessary.
- `strict` requires authenticated DoT and fails DNS resolution when TLS is unavailable.

DNS is disabled by default. Enable it only after reviewing the target connection and resolver settings:

```yaml
manage_dns: true
dns_mode: opportunistic
```

When overriding `dns_config` at host or group scope, include the complete dictionary from `inventory/group_vars/all.yml` because ordinary Ansible dictionary precedence may replace the whole value.

Test `strict` mode only on a VM with console access first. Networks that block TCP port 853 or require a captive portal cannot support strict DoT without additional handling.

## Repository layout

```text
site.yml                 Main playbook
playbooks/               Package-only and DNS-only playbooks
roles/                   Common, package, and DNS roles
inventory/group_vars/    Shared defaults loaded by every playbook
host_vars/               Private per-host overrides
inventory/               Private inventory and committed example
ansible.cfg              Repository Ansible configuration
```

## Development checks

```bash
ansible-playbook site.yml --syntax-check
```
