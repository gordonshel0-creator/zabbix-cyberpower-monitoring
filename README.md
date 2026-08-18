# Zabbix and CyberPower UPS Monitoring with Ansible

[English](README.md) | [Русский](README_RU.md)

Ansible project that deploys Zabbix 6.0 LTS with MariaDB and Nginx on Ubuntu
22.04 and configures a Linux Zabbix agent to collect CyberPower UPS metrics
through the PowerPanel `pwrstat` utility.

## Features

- repeatable Zabbix server deployment;
- MariaDB database with `utf8mb4_bin` collation;
- database credentials kept outside the repository and compatible with Ansible Vault;
- Nginx frontend configuration;
- least-privilege sudo rule limited to `pwrstat -status`;
- custom UPS items for model, firmware, state, voltage, battery, runtime, load, and the last power event;
- example-only hosts and documentation-range IP addresses.

## Architecture

```text
CyberPower UPS
      |
 PowerPanel/pwrstat
      |
 Zabbix agent ------> Zabbix server ------> MariaDB
                            |
                          Nginx
```

## Requirements

- Ansible Core 2.15+;
- `community.mysql` collection;
- Ubuntu 22.04 target for the Zabbix server;
- Debian/Ubuntu target with CyberPower PowerPanel installed for UPS monitoring;
- SSH access with sudo privileges.

## Quick start

```bash
ansible-galaxy collection install -r requirements.yml
cp inventories/production/hosts.example.yml inventories/production/hosts.yml
cp inventories/production/group_vars/all.example.yml inventories/production/group_vars/all.yml
ansible-vault encrypt inventories/production/group_vars/all.yml
ansible-playbook playbooks/site.yml --ask-vault-pass
```

Test a UPS item on the agent host:

```bash
zabbix_agentd -t ups.model
```

Create matching items in the Zabbix frontend with keys such as `ups.input`,
`ups.battery`, and `ups.load`. Importing a reusable Zabbix template can be added
as a future improvement.

## Security

Never commit real inventory files, passwords, API tokens, database dumps, or
private network details. The values committed here are placeholders. Restrict
network access to the Zabbix frontend and enable TLS before an Internet-facing
deployment.

## References

- [Official Zabbix 6.0 download instructions](https://www.zabbix.com/download?zabbix=6.0&os_distribution=ubuntu&os_version=22.04&components=server_frontend_agent&db=mysql&ws=nginx)
- [Official database creation documentation](https://www.zabbix.com/documentation/current/en/manual/appendix/install/db_scripts)
- [Official user parameters documentation](https://www.zabbix.com/documentation/current/en/manual/config/items/userparameters)
