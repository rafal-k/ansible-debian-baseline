# Ansible Debian Baseline

[![Validate](https://github.com/rafal-k/ansible-debian-baseline/actions/workflows/validate.yml/badge.svg)](https://github.com/rafal-k/ansible-debian-baseline/actions/workflows/validate.yml)

A reusable Debian-family baseline for provisioning Debian and Ubuntu
hypervisors, personal desktops, professional workstations, and servers with
Ansible. It installs profile-selected packages and can configure DNS through an
integrated NetworkManager and systemd-resolved stack.

## Requirements

- A control machine with Ansible installed
- SSH access and sudo privileges
- A non-root `target_user` for desktop applications and group membership

Install Ansible through your operating system packages or an isolated `pipx`
environment. Managed Debian-family hosts need OpenSSH and sudo access. The
playbooks automatically bootstrap `python3` and `python3-apt` before gathering
facts or using Ansible's Debian modules. They also install `python3-debian`,
which Ansible requires to manage third-party repositories in Deb822 format.

## Configure inventory

```bash
cp inventory/hosts.example.yml inventory/hosts.yml
```

Edit the private inventory and set both the SSH login and intended desktop account where appropriate:

```yaml
all:
  children:
    personal:
      hosts:
        personal-vm:
          ansible_host: 192.168.1.100
          ansible_user: admin
          target_user: alice

    workstation:
      hosts:
        workstation-vm:
          ansible_host: 192.168.1.101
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
ansible-playbook playbooks/dns-only.yml -e manage_dns=true --ask-become-pass
ansible-playbook playbooks/firewall-only.yml -e manage_firewall=true --ask-become-pass
ansible-playbook site.yml --tags docker,github_cli --ask-become-pass
```

The main playbook asks whether to install packages and configure DNS. Selecting
DNS in that prompt does not bypass the safety opt-in: `manage_dns` must also be
enabled in inventory or passed as an extra variable.

For non-interactive full provisioning, provide the prompt variables explicitly:

```bash
ansible-playbook site.yml \
  -e confirm_packages=yes \
  -e confirm_dns=yes \
  -e manage_dns=true \
  --ask-become-pass
```

Set `system_update=true` to enable a distribution upgrade. Use `--limit` when
testing changes against a specific host.

## Configuration

Defaults live in `inventory/group_vars/all.yml`. Important settings are:

- `target_user`: account receiving desktop files and supplemental groups
- `profile_packages`: repository packages selected by the machine profile
- `enabled_external_apps`: third-party applications selected by the profile
- `package_config`: shared installer settings, URLs, checksums, and signing keys
- `manage_dns`: explicit opt-in for managed DNS
- `dns_mode`: `plain`, `opportunistic`, or `strict`
- `manage_firewall`: explicit opt-in for UFW management
- `firewall_trusted_lan_cidrs`: networks permitted to reach SSH and, where selected, KDE Connect
- `system_update`: whether to perform a distribution upgrade

The project provides four inventory profiles: `hypervisors`, `personal`,
`workstation`, and `servers`. Their package and application selections live in
matching `inventory/group_vars/<profile>.yml` files. Add an individual package
or application through `additional_profile_packages` or
`additional_external_apps` in `host_vars` only when a machine intentionally
differs from its profile.

`baseline_packages` is installed on every managed host. `profile_packages` and
`enabled_external_apps` replace their empty defaults for the selected profile;
`additional_profile_packages` and `additional_external_apps` extend that
selection for a specific host.

Assign each host to at most one of the four profiles. All playbooks check
direct and inherited group membership before changing that host. For example,
a host in both `personal` and `workstation` fails validation because the
profiles define competing package and application lists. Other groups such
as `office` are fine. Hosts without a profile use the common baseline plus
any host-specific additions.

## Safety notes

- SSH host-key verification is enabled. Add managed hosts to `known_hosts` before running the playbooks.
- DNS changes can interrupt an SSH session. Test DNS playbooks on a console-accessible host first.
- Failed resolution tests trigger an automatic best-effort rollback. Console access is still recommended because a lost SSH transport can prevent Ansible from executing its rescue tasks.
- Third-party applications are selected by the machine profile. Review each
  profile's package list and enabled application list before deployment.
- The physical host profile intentionally contains only virtualization and
  maintenance tooling.
- Docker and GitHub CLI repositories use scoped signing keys and Deb822 source
  definitions.
- Slack's Packagecloud repository is preserved but disabled because its current
  metadata signature is incompatible with Debian's OpenPGP policy. The role
  instead discovers the latest package through Slack's official download page,
  validates Slack's pinned signing-key fingerprint, and verifies the downloaded
  package with `debsig-verify` before installation. Slack updates therefore run
  through this playbook rather than APT.
- On a fresh target, the bootstrap may install `python3` and `python3-apt` even
  during check mode; these packages are required before Ansible can simulate
  Debian package changes.
- Check mode is useful but cannot fully predict command-driven NetworkManager and installer behavior.
- UFW management is disabled by default. It uses deny-incoming, allow-outgoing,
  deny-routed defaults and only allows SSH from the configured trusted networks.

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

### Managed firewall

The firewall role uses UFW and is intentionally disabled by default. Before
enabling it, list every network from which Ansible or SSH administration must
remain possible. This can include a libvirt network for VM testing as well as
your physical LAN:

```yaml
manage_firewall: true
firewall_trusted_lan_cidrs:
  - "192.168.1.0/24"
  - "192.168.122.0/24"
```

The role enables IPv6 support, low logging, `deny incoming`, `allow outgoing`,
and `deny routed`. It adds TCP/22 rules only for those networks before enabling
UFW. The `personal` and `hypervisors` profiles also set
`firewall_allow_kde_connect: true`, which opens TCP and UDP ports 1714–1764 to
the same trusted networks. Set that value to `false` in host variables when it
is not needed.

The role never runs `ufw reset` and never removes unrelated administrator
rules. Test firewall activation through a VM console or an already-open SSH
session before relying on it for remote-only access.

For a first activation, prefer the dedicated playbook and pass the trusted
networks explicitly if they are not already stored in private inventory:

```bash
ansible-playbook playbooks/firewall-only.yml --limit test-vm \
  -e manage_firewall=true \
  -e '{"firewall_trusted_lan_cidrs":["192.168.122.0/24"]}' \
  --ask-become-pass
```

## Repository layout

```text
site.yml                 Main playbook
playbooks/               Package-only and DNS-only playbooks
roles/                   Common, package, and DNS roles
inventory/group_vars/    Shared defaults and profile selections
host_vars/               Private per-host overrides
inventory/               Private inventory and committed example
ansible.cfg              Repository Ansible configuration
```

### Workspace profiles

| Profile | Intended machine | Selected software |
| --- | --- | --- |
| `hypervisors` | Physical host | Libvirt/QEMU and maintenance tools; no personal or work apps |
| `personal` | Private desktop VM | Personal communication, notes, password management, and privacy tools |
| `workstation` | Professional desktop VM | Development, collaboration, Docker, and security-testing tools |
| `servers` | Headless host | Common baseline only unless extended deliberately |

Profiles are an organizational boundary, not a complete security boundary. The
physical host remains trusted: it can access VM storage, memory, display, and
virtual devices. Avoid unnecessary shared folders, clipboard sharing, and USB
passthrough between personal and workstation VMs.

Slack can be selected in more than one profile. Each VM has its own Slack
application data and login state, so personal and workstation profiles can use
different Slack workspaces while sharing the same verified installer.

## Development checks

GitHub Actions runs `ansible-lint` and syntax-checks all three playbooks on each
push and pull request. Run the equivalent checks locally with:

```bash
ansible-lint
ansible-playbook -i inventory/hosts.example.yml site.yml --syntax-check
ansible-playbook -i inventory/hosts.example.yml playbooks/packages-only.yml --syntax-check
ansible-playbook -i inventory/hosts.example.yml playbooks/dns-only.yml --syntax-check
ansible-playbook -i inventory/hosts.example.yml playbooks/firewall-only.yml --syntax-check
```
