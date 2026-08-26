# Release and Versioning

Projects should use Semantic Versioning when releases are meaningful.

## Format

```text
MAJOR.MINOR.PATCH
```

Example:

```text
v1.4.2
```

## Rules

### MAJOR

Incompatible changes:

```text
v1.0.0 → v2.0.0
```

### MINOR

Backward-compatible functionality:

```text
v1.2.0 → v1.3.0
```

### PATCH

Backward-compatible bug fixes:

```text
v1.3.0 → v1.3.1
```

## Early Development

Projects may use:

```text
v0.1.0
v0.2.0
v0.3.0
```

while architecture and interfaces are evolving.

Version `1.0.0` should represent a stable and usable release.

## Release Checklist

- [ ] Tests pass
- [ ] CI passes
- [ ] Documentation updated
- [ ] Changelog updated when applicable
- [ ] Version updated
- [ ] Git tag created
- [ ] Release notes published
