# Ansible Role: Zuul

[![CI](https://github.com/halif/ansible-role-zuul/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/halif/ansible-role-zuul/actions)
[![Ansible Galaxy](https://img.shields.io/badge/Ansible%20Galaxy-halif.zuul-blue?logo=ansible)](https://galaxy.ansible.com/ui/standalone/roles/halif/zuul/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Ansible](https://img.shields.io/badge/Ansible-Core%20%3E%3D%202.17-red?logo=ansible)](https://docs.ansible.com/)
[![Debian](https://img.shields.io/badge/Debian-12-A81D33?logo=debian&logoColor=white)](https://www.debian.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Rocky Linux](https://img.shields.io/badge/Rocky_Linux-9-10B981?logo=rockylinux&logoColor=white)](https://rockylinux.org/)

An Ansible role to install, configure, and manage [Zuul CI](https://zuul-ci.org/).

The role supports both single-node and distributed deployments, allowing Zuul components to run together on one host or independently across multiple hosts.

## Features

- Install Zuul in an isolated Python virtual environment.
- Support for Debian, Ubuntu, and Rocky Linux.
- Configurable Zuul version.
- Flexible component selection.
- Single-node and distributed deployments.
- ZooKeeper TLS configuration.
- PostgreSQL database configuration.
- Dedicated system user and directory management.
- systemd unit installation and service management.
- Optional Ansible runtime management for executors.
- Molecule testing and GitHub Actions CI.

## Supported Platforms

| Operating System | Version | Status |
|---|---|---|
| Debian | 12 (Bookworm) | Supported |
| Ubuntu | 24.04 (Noble) | Supported |
| Rocky Linux | 9 | Supported |

## Zuul Components

Components are selected using the `zuul_components` variable.

| Component | Description |
|---|---|
| `scheduler` | Main Zuul scheduler |
| `executor` | Executes Ansible jobs |
| `web` | Zuul web interface and API |
| `merger` | Handles repository merge operations |
| `fingergw` | Provides build log streaming |
| `launcher` | Manages build nodes and resources |

For new installations, Zuul Launcher is used instead of Nodepool.

Components can run on a single server or be distributed across multiple hosts.

## Requirements

- Ansible Core >= 2.17.
- Python >= 3.11 on target hosts.
- An external ZooKeeper cluster with TLS enabled.
- An external PostgreSQL database.
- Network connectivity between Zuul components and their dependencies.

This role does not install or manage ZooKeeper or PostgreSQL.

## Installation

### Ansible Galaxy

Install the role:

```bash
ansible-galaxy role install halif.zuul
```

Or add it to `requirements.yml`:

```yaml
---
roles:
  - name: halif.zuul
```

Install dependencies:

```bash
ansible-galaxy role install -r requirements.yml
```

### From GitHub

```bash
ansible-galaxy role install git+https://github.com/halif/ansible-role-zuul.git
```

## Configuration

The following example demonstrates a basic single-node deployment.

### Playbook

```yaml
---
- name: Deploy Zuul
  hosts: zuul
  become: true

  roles:
    - role: halif.zuul
```

### Inventory

```ini
[zuul]
zuul01.example.com
```

### Variables

Create `group_vars/zuul.yml`:

```yaml
---
# Zuul version
zuul_version: "15.1.0"

# Components to install and configure
zuul_components:
  - scheduler
  - executor
  - web
  - launcher

# ZooKeeper configuration
zuul_zookeeper_hosts:
  - "zk01.example.com:2281"
  - "zk02.example.com:2281"
  - "zk03.example.com:2281"

# ZooKeeper TLS certificates
zuul_zookeeper_tls_cert: /etc/zuul/tls/zookeeper-client.crt
zuul_zookeeper_tls_key: /etc/zuul/tls/zookeeper-client.key
zuul_zookeeper_tls_ca: /etc/zuul/tls/zookeeper-ca.crt

# PostgreSQL connection
zuul_database_uri: "{{ vault_zuul_database_uri }}"

# Encryption key for private data stored in ZooKeeper
zuul_keystore_password: "{{ vault_zuul_keystore_password }}"

# Public URL of Zuul Web
zuul_web_root: "https://zuul.example.com/"

# Manage Ansible runtimes
zuul_manage_ansible: true

# Manage systemd services
zuul_manage_services: true
```

Sensitive values should be stored using Ansible Vault.

For example, ZooKeeper TLS certificates can be copied from the Ansible controller by specifying:

```yaml
zuul_zookeeper_tls_cert_src: files/zookeeper-client.crt
zuul_zookeeper_tls_key_src: files/zookeeper-client.key
zuul_zookeeper_tls_ca_src: files/zookeeper-ca.crt
```

When source paths are not specified, the role expects the certificate files to exist at their configured destination paths.

## Distributed Deployment

The role supports running different Zuul components on different hosts.

For example:

**Controller (`group_vars/zuul_controller.yml`):**

```yaml
---
zuul_components:
  - scheduler
  - web
```

**Executors (`group_vars/zuul_executors.yml`):**

```yaml
---
zuul_components:
  - executor
```

**Merger (`group_vars/zuul_merger.yml`):**

```yaml
---
zuul_components:
  - merger
```

**Launcher (`group_vars/zuul_launcher.yml`):**

```yaml
---
zuul_components:
  - launcher
```

All hosts use the same `halif.zuul` role with their own component configuration.

Shared ZooKeeper, database, TLS, and other required settings should be provided through common inventory variables.

## Role Variables

The following are the main configuration variables.

| Variable | Default | Description |
|---|---|---|
| `zuul_version` | `15.1.0` | Zuul version |
| `zuul_user` | `zuul` | System user |
| `zuul_group` | `zuul` | System group |
| `zuul_home` | `/var/lib/zuul` | Zuul home directory |
| `zuul_components` | See defaults | Components installed on this host |
| `zuul_zookeeper_hosts` | `[]` | ZooKeeper endpoints |
| `zuul_zookeeper_tls_cert` | `/etc/zuul/tls/zookeeper-client.crt` | Client certificate |
| `zuul_zookeeper_tls_key` | `/etc/zuul/tls/zookeeper-client.key` | Client private key |
| `zuul_zookeeper_tls_ca` | `/etc/zuul/tls/zookeeper-ca.crt` | ZooKeeper CA certificate |
| `zuul_database_uri` | `""` | SQLAlchemy database URI |
| `zuul_keystore_password` | `""` | ZooKeeper encryption password |
| `zuul_web_root` | `""` | Public Zuul Web URL |
| `zuul_manage_ansible` | `true` | Manage Ansible runtimes |
| `zuul_install_system_packages` | `true` | Install OS dependencies |
| `zuul_manage_services` | `true` | Manage systemd services |

For the complete list of configurable variables and their defaults, see `defaults/main.yml`.

## Service Management

By default, the role installs, enables, and starts the selected Zuul services.

Service management can be disabled:

```yaml
zuul_manage_services: false
```

When disabled, the role still installs Zuul, updates its configuration, and creates systemd unit files, but does not reload systemd or start, stop, or restart services.

This option is useful for Molecule testing and configuration-only deployments.

## Testing

The role uses Molecule with the Docker driver.

Supported test platforms:

- Debian 12
- Ubuntu 24.04
- Rocky Linux 9

Install development dependencies:

```bash
python3 -m pip install -r requirements-test.txt
```

Run linting:

```bash
ansible-lint
```

Run Molecule tests:

```bash
molecule test
```

The CI pipeline runs linting and Molecule tests across the supported operating systems using GitHub Actions.

## License

MIT

## Author

**halif**

GitHub: [https://github.com/halif](https://github.com/halif)

## Links

- [Zuul Documentation](https://zuul-ci.org/docs/zuul/latest/)
- [Zuul Releases](https://zuul-ci.org/docs/zuul/latest/releasenotes.html)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [Project Repository](https://github.com/halif/ansible-role-zuul)