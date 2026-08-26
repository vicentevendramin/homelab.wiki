# Branch Convention

Branches should follow a predictable naming convention.

## Format

```text
<type>/<issue-number>-<short-description>
```

## Branch Types

```text
feat/
fix/
refactor/
docs/
test/
ci/
security/
build/
```

## Examples

```text
feat/42-proxmox-vm-module
fix/57-terraform-provider-config
refactor/61-ansible-roles
docs/12-network-architecture
test/33-api-integration-tests
ci/48-terraform-validation
security/72-ssh-hardening
```

## Rules

- Use lowercase names.
- Use hyphens instead of spaces.
- Keep branch names concise.
- Include the GitHub Issue number whenever possible.
- One branch should represent one logical change.
- Delete merged branches when no longer needed.
