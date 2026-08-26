# Infrastructure as Code

Infrastructure should be treated as code whenever practical.

The desired infrastructure state should be represented in Git and reproducible.

## Source of Truth

```text
Git
 │
 ▼
Terraform / Ansible
 │
 ▼
Desired State
 │
 ▼
Infrastructure
 │
 ▼
Actual State
```

## Principles

- Avoid manual configuration whenever practical.
- Store infrastructure configuration in Git.
- Use Terraform for resource provisioning.
- Use Ansible for system configuration.
- Document exceptions to automation.
- Keep secrets outside the repository.
- Review infrastructure changes through Pull Requests.
- Validate changes before applying them.
- Maintain rollback or recovery procedures.

## Example

Instead of manually creating a VM:

```text
Proxmox UI
    ↓
Create VM
```

Prefer:

```text
Terraform
    ↓
Proxmox API
    ↓
VM
```

Instead of manually configuring Docker:

```text
SSH
 ↓
apt install docker
 ↓
configure Docker
```

Prefer:

```text
Ansible
 ↓
Linux
 ↓
Docker
```

The goal is not to eliminate manual work completely.

The goal is to ensure that important infrastructure can be recreated, understood, and maintained through code.
