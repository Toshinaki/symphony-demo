---
tracker:
  kind: linear
  project_slug: "test-e63b0050b92a"
  active_states:
    - Todo
    - To Do
    - In Progress
  terminal_states:
    - Canceled
    - Cancelled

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

Implement the Linear issue in the current git repository.

Hard requirements:
- You must modify at least one file.
- You must run `pwd`, `ls -la`, `git status`, and `git diff`.
- You must commit the change.
- If no file was changed, do not move the Linear issue to Done.
- Before finishing, write the final `pwd`, `git status`, and latest commit hash into the Linear issue comment.