# Ansible Linux Hardening

An Ansible playbook that applies baseline security settings to Ubuntu/Debian hosts using native Ansible collections (`ansible.builtin`, `ansible.posix`, `community.general`).

## What It Configures
- **Package updates:** Refreshes apt cache and runs a safe upgrade.
- **Firewall (UFW):** Allows the configured SSH port (`ssh_port`, default `2222`), sets default `deny` incoming / `allow` outgoing, and enables UFW.
- **SSH configuration:** Creates a one-time backup of `/etc/ssh/sshd_config` (`force: false`), updates the `Port` directive with `sshd -t -f %s` validation, and restarts `ssh` via a handler only when changed.
- **Kernel parameters (`sysctl`):** Enables `net.ipv4.tcp_syncookies` and optionally disables IPv6 (`disable_ipv6`, default `true`).

## Prerequisites & Usage

```bash
git clone https://github.com/Zeskr/Ansible-Linux-Hardening.git
cd Ansible-Linux-Hardening

ansible-galaxy collection install -r requirements.yml
cp inventory.ini.example inventory.ini
# Edit inventory.ini with your target host

# Dry run first
ansible-playbook -i inventory.ini hardening.yaml --check --diff -K

# Apply changes
ansible-playbook -i inventory.ini hardening.yaml -K
```

## Notes & Limitations
- Designed as a single-host/lab baseline rather than a full CIS benchmark role.
- Verify you can connect on port `2222` (or your chosen `ssh_port`) before closing your existing SSH session.
- On newer Ubuntu releases that use `systemd` socket activation (`ssh.socket`), update or disable `ssh.socket` before expecting `Port` changes in `sshd_config` to take effect.
- Drop-in files under `/etc/ssh/sshd_config.d/*.conf` can override directives in `/etc/ssh/sshd_config`.
- Does not configure key-only SSH auth, `PermitRootLogin`, Fail2ban, or audit logging (`auditd`).

## Proof of Concept (Original Lab Run)
Screenshots from the initial lab execution and post-deployment verification:

![Ansible Playbook Execution](ansible-exec.png)
![Verification](ansible-verify.png)
