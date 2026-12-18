# Afrowave Shared Agent Standards

Reusable, vendor-neutral instructions for human and AI collaborators. Import or adapt these templates into each project; project-specific rules take precedence where they are stricter. These are proposals for adoption, not claims that external agents automatically read them.

- [Common agent charter](COMMON-AGENT-CHARTER.md)
- [Git collaboration and branch policy](GIT-WORKFLOW.md)
- [External agent orchestration and qualification](AGENT-LAB-ROADMAP.md)

## Suggested integration
Copy the common charter into AGENTS.md or reference it explicitly from an agent's supported configuration. For Hermes, Goose, Codex CLI, and other runtimes, verify the supported prompt/configuration loading mechanism rather than assuming a common filename. Keep a version/source link in project instructions. Never silently override the owner's instructions.
