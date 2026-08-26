# Commit Convention

This project follows the Conventional Commits specification.

## Format

```text
<type>(<scope>): <description>
```

## Commit Types

| Type | Description |
|---|---|
| `feat` | New functionality |
| `fix` | Bug fix |
| `docs` | Documentation |
| `refactor` | Restructuring without behavior changes |
| `test` | Tests |
| `ci` | CI/CD changes |
| `build` | Build or dependency changes |
| `perf` | Performance improvements |
| `security` | Security-related changes |
| `chore` | Maintenance |

## Common Scopes

```text
terraform
ansible
proxmox
docker
network
api
database
redis
kubernetes
helm
argocd
monitoring
security
ci
docs
```

## Examples

```text
feat(terraform): add Proxmox VM module
fix(ansible): fix Docker installation on Debian
docs(readme): document infrastructure architecture
refactor(terraform): extract VM configuration into variables
test(api): add Proxmox client integration tests
ci(gitlab): add Terraform validation pipeline
build(docker): optimize application image
perf(api): reduce database connection overhead
security(ssh): disable password authentication
chore(deps): update Terraform provider
```

## Avoid

```text
update
fix stuff
changes
feat: things
```

## Commit Size

Keep commits small and focused.

Prefer:

```text
feat(terraform): add VM variables
feat(terraform): add VM resource
test(terraform): validate VM configuration
docs(terraform): document VM module
```

over:

```text
feat: implement entire infrastructure
```

## Breaking Changes

For incompatible changes, use `!`:

```text
feat(api)!: replace VM deployment endpoint
```

Optionally explain the change using:

```text
BREAKING CHANGE: the /v1/deploy endpoint now requires a project_id.
```
