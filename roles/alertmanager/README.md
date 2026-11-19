# Ansible role: alertmanager

Installs a **pinned** Alertmanager release as a versioned binary (`/usr/local/bin/alertmanager-<ver>`, symlinked to `alertmanager`), a hardened systemd unit and a validated config (`amtool check-config`).

| Variable | Default | Description |
|---|---|---|
| `alertmanager_version` | `0.28.1` | Pinned release. Bump explicitly to upgrade |
| `alertmanager_listen_address` | `127.0.0.1:9093` | Loopback only; Prometheus is on the same host |
| `alertmanager_receivers` | `[default]` | Receivers; set real ones in `group_vars/monitoring.yml` (secrets via vault) |
| `alertmanager_route` | see defaults | Root route |
| `alertmanager_inhibit_rules` | see defaults | Inhibition rules |

```
ansible-playbook -i inventory/ prometheus.yml --tags alertmanager
```
