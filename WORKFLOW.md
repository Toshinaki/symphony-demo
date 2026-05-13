---
tracker:
  kind: linear
  project_slug: "test-e63b0050b92a"

workspace:
  root: ~/symphony-workspaces
  hooks:
    after_create: |
      git clone https://github.com/Toshinaki/symphony-demo.git .

agent:
  kind: codex

codex:
  command: /usr/local/bin/codex app-server
  approval_policy: never
---

Implement the Linear issue.

Rules:
- Keep changes small
- Add tests if needed
- Commit changes