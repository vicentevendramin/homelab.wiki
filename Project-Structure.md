# Project Structure

All Homelab projects should follow a consistent repository structure where practical.

A typical project may look like:

```text
project/
├── README.md
├── SPEC.md
├── CONTRIBUTING.md
├── CHANGELOG.md
│
├── docs/
│   ├── architecture.md
│   ├── deployment.md
│   └── troubleshooting.md
│
├── src/
├── tests/
│
├── terraform/
├── ansible/
├── docker/
│
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
│
└── .gitignore
```

Not every project needs every directory.

The structure should reflect the actual requirements of the project rather than following a rigid template.
