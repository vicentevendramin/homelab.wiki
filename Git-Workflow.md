# Git Workflow

This project follows a lightweight Git workflow inspired by professional software engineering practices.

## Workflow

```text
Issue
  ↓
Feature Branch
  ↓
Implementation
  ↓
Pull Request
  ↓
CI / Validation
  ↓
Review
  ↓
Merge
  ↓
Issue Closed
```

## General Rules

- Do not push directly to `main`.
- Every meaningful change should be associated with a GitHub Issue.
- Create a dedicated branch for each change.
- Keep commits small and focused.
- Use Conventional Commits.
- Open a Pull Request before merging.
- Ensure CI checks pass before merging.
- Update documentation when necessary.
- Keep `main` stable.

## Example

Issue:

```text
#42 - Provision development VM
```

Branch:

```text
feat/42-provision-development-vm
```

Commits:

```text
feat(terraform): add VM variables
feat(terraform): add development VM resource
test(terraform): validate VM configuration
docs(terraform): document VM provisioning
```

Pull Request:

```text
feat/42-provision-development-vm → main
```
