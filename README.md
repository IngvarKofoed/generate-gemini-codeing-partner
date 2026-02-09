# Generate Coding Partner

A Claude Code skill that generates a project-specific **Gemini CLI coding partner** skill file.

When invoked, it analyzes your project — tech stack, architecture, conventions, and tooling — then produces a tailored `SKILL.md` that teaches Claude Code to use Gemini CLI as a second opinion and review partner throughout your workflow.

## What It Does

1. **Reads** the included [template](template.md) — a structured skill definition for using Gemini CLI as a coding partner
2. **Analyzes** your project (dependencies, structure, CLAUDE.md, existing skills, MCP servers, docs)
3. **Fills in** project-specific placeholders with real examples, tools, and workflows
4. **Writes** the result to `.claude/skills/gemini-coding-partner/SKILL.md` in your project

The generated skill tells Claude Code *when* and *how* to consult Gemini CLI — plan reviews, architectural decisions, code reviews, debugging, and more — grounded in your actual codebase.

## Installation

Clone this repo into your `~/.claude/skills/` directory:

```bash
git clone git@github.com:IngvarKofoed/generate-codeing-partner.git \
  ~/.claude/skills/generate-codeing-partner
```

That's it. The skill is now available in Claude Code.

## Usage

From Claude Code, run:

```
/generate-codeing-partner
```

Or just ask naturally:

```
Generate a Gemini coding partner for this project
```

Claude Code will analyze your project and write the result to `.claude/skills/gemini-coding-partner/SKILL.md` in your current project.

## Examples

### React + TypeScript project

The generator might produce entries like:

```markdown
| **Reviewing component patterns** | Ask Gemini to review component composition and hook usage |
| **API contract changes** | Validate API types and client/server alignment with Gemini |
```

```
# Review a component for React best practices
ask-gemini prompt: "@src/components/Dashboard.tsx Review this component for performance issues, unnecessary re-renders, and hook usage."

# Validate API types
ask-gemini prompt: "@src/types/api.ts @src/api/client.ts Check that the client types match the API contract."
```

### Python + FastAPI project

```markdown
| **Database migrations** | Review schema changes with Gemini before running migrations |
| **Endpoint design** | Get feedback on REST API design and Pydantic models |
```

```
# Review a migration
ask-gemini prompt: "@alembic/versions/003_add_users.py Review this migration for safety. Can it be rolled back?"

# Review endpoint design
ask-gemini prompt: "@app/routers/users.py Review the endpoint design, error handling, and response models."
```

### Go microservice

```markdown
| **Concurrency patterns** | Validate goroutine and channel usage with Gemini |
| **Interface design** | Get feedback on interface boundaries between packages |
```

```
# Review concurrency code
ask-gemini prompt: "@internal/worker/pool.go Review this worker pool for race conditions and proper shutdown handling."

# Validate interface design
ask-gemini prompt: "@internal/storage/store.go Is this interface well-scoped or should it be split?"
```

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Skill definition — steps and guidelines for the generator |
| `template.md` | Template for the generated coding partner skill |

## Why?

Getting a second opinion on plans, architecture, and code catches mistakes early. This skill automates the setup so every project gets a coding partner tuned to its specific stack and conventions — no manual configuration needed.
