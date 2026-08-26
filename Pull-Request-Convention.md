# Pull Request Convention

Pull Requests are used to review and validate changes before they are merged into `main`.

## Requirements

Every PR should:

- Reference a GitHub Issue.
- Clearly describe the changes.
- Pass automated validation.
- Include relevant tests.
- Include documentation updates when necessary.
- Describe infrastructure impact when applicable.
- Identify potential risks.
- Explain rollback procedures for risky changes.

## Pull Request Template

```markdown
## Summary

Describe what this PR changes.

## Related Issue

Closes #

## Changes

- Change 1
- Change 2
- Change 3

## Testing

- [ ] Unit tests
- [ ] Integration tests
- [ ] Terraform validation
- [ ] Terraform plan
- [ ] Ansible validation
- [ ] Manual validation

## Infrastructure Impact

- [ ] No infrastructure impact
- [ ] Creates resources
- [ ] Modifies resources
- [ ] Deletes resources
- [ ] Changes networking
- [ ] Changes security configuration

## Documentation

- [ ] Documentation updated
- [ ] No documentation changes required

## Risks

Describe possible risks or side effects.

## Rollback

Describe how the change can be reverted.
```

## Merge Requirements

Before merging:

- CI must pass.
- The change must be validated.
- Documentation must be updated when necessary.
- Infrastructure changes must have a rollback strategy.
- The PR should be reviewed when practical.

For personal projects, self-review is acceptable, but the same checklist should still be followed.
