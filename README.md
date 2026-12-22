# Ansible Configuration Management: Multi-Tier Platform

An Ansible automation project demonstrating configuration management,
multi-tier deployment, security hardening, encrypted secrets, and
rolling application deployment with automatic rollback.

## Architecture

- web1: Nginx application server
- web2: Nginx application server
- db1: MariaDB database server
- Controller: Ubuntu EC2

## Implemented Capabilities

- Nested inventory groups and host-specific variables
- Baseline configuration and user management
- Custom Ansible facts
- Reusable Nginx role and Jinja2 templates
- MariaDB role and encrypted Ansible Vault variables
- Database connectivity verification
- Application health endpoint
- Rolling deployment and automatic rollback
- SSH root-login hardening
- Integrated site playbook and idempotency verification

## Run

    ansible-inventory --graph
    ansible all -m ansible.builtin.ping
    ansible-playbook site.yml
    ansible-playbook playbooks/deploy.yml -e target_version=1.1.0
    ansible-lint

## Security

Vault passwords, private SSH keys, and local authorized_keys files
must never be committed to version control.

Create your own Vault password file before running the database playbook.

The Docker build requires your own public SSH key at
docker/authorized_keys.
