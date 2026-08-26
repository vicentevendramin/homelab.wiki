# Issue Convention

GitHub Issues define and track units of work.

Each issue should describe a specific problem, feature, task, or improvement.

## A Good Issue Answers

1. What needs to be done?
2. Why is it needed?
3. What are the requirements?
4. How will we know it is complete?

Avoid overly broad issues.

Bad:

```text
Terraform
```

Good:

```text
Provision the development VM using Terraform
```

## Feature Issue Template

```markdown
## Summary

Describe what needs to be implemented.

## Motivation

Explain why this feature is needed.

## Requirements

- [ ] Requirement 1
- [ ] Requirement 2
- [ ] Requirement 3

## Technical Considerations

Describe constraints, dependencies, and architectural considerations.

## Acceptance Criteria

- [ ] Feature works as expected.
- [ ] Automated tests are implemented where applicable.
- [ ] Documentation is updated.
- [ ] No known regressions are introduced.

## Related

- Related issue:
- Related documentation:
```

## Bug Issue Template

```markdown
## Description

Describe the problem.

## Environment

- OS:
- Version:
- Component:
- Deployment:

## Steps to Reproduce

1. Step one
2. Step two
3. Step three

## Expected Behavior

Describe what should happen.

## Actual Behavior

Describe what actually happens.

## Logs / Evidence

```text
Paste relevant logs here.
```

## Possible Cause

Describe the suspected cause if known.

## Acceptance Criteria

- [ ] Root cause identified.
- [ ] Fix implemented.
- [ ] Regression test added where applicable.
- [ ] Documentation updated if necessary.
```
