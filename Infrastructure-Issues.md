# Infrastructure Issue Convention

Infrastructure changes require additional information because they can affect running services and physical resources.

## Infrastructure Change Template

```markdown
## Objective

Describe the infrastructure change.

## Current State

Describe the current infrastructure.

## Desired State

Describe the expected infrastructure after the change.

## Resources

- VM:
- CPU:
- RAM:
- Storage:
- Network:
- GPU:

## Implementation

- [ ] Terraform changes
- [ ] Ansible changes
- [ ] Network configuration
- [ ] Security configuration
- [ ] Documentation

## Validation

- [ ] Terraform plan reviewed
- [ ] Terraform apply successful
- [ ] VM/service is reachable
- [ ] Health checks pass
- [ ] Logs verified
- [ ] Recovery procedure tested

## Rollback

Describe how the change can be reverted.

## Acceptance Criteria

- [ ] Infrastructure matches the desired state.
- [ ] Configuration is reproducible.
- [ ] Documentation is updated.
- [ ] Existing workloads are not broken.
```
