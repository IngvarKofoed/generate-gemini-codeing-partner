# Gemini CLI - Coding Partner

**Server**: `gemini-cli`

Gemini CLI is your **coding partner** and **second opinion**. Invoke it naturally and frequently.

## File Context with `@` Syntax

Include files in prompts using `@path/to/file` to give Gemini direct access to file contents. Use this whenever your question relates to specific code.

- `@src/auth/login.ts` — include a single file
- `@src/api/*.ts` — glob patterns work too
- Multiple files: `"@src/model.ts @src/schema.ts Are these in sync?"`

Always prefer `@` over pasting code into prompts — it's more accurate and keeps prompts clean.

## When to Use Gemini CLI

| Situation | Action |
|-----------|--------|
| **Creating implementation plans** | Review with Gemini before presenting to user |
| **Making architectural decisions** | Ask Gemini for review before committing |
| **Implementing complex logic** | Get a second opinion on the approach |
| **Debugging difficult issues** | Brainstorm solutions together |
| **Writing critical code paths** | Request implementation review |
| **Choosing between approaches** | Use `brainstorm` for systematic analysis |
| **Reviewing your own changes** | Ask for code review feedback |
| **Uncertain about best practices** | Get expert guidance |
| **User instructions seem unclear** | Validate understanding and approach |
| **Considering pushing back on user** | Validate your concerns before raising them |
| [FILL IN PROJECT SPECIFIC WHEN TO USE HERE] | |

## When NOT to Use Gemini CLI

Skip Gemini for:
- **Trivial changes** — typos, rename a variable, add an import
- **Tasks you're fully confident about** — no ambiguity, no risk
- **Simple file reads or searches** — use your own tools directly
- **Repeating a question you already asked** — reuse the previous answer

The round-trip has latency. Only invoke it when the second opinion adds value.

## Tools

| Tool | Purpose | Use When |
|------|---------|----------|
| `ask-gemini` | General coding questions, reviews, feedback | Default choice for coding assistance |
| `brainstorm` | Structured ideation with frameworks | Complex problems with multiple solutions |
| `ask-gemini` with `changeMode: true` | Get structured edit suggestions that you can apply | Need specific code changes proposed by Gemini |
| `ask-gemini` with `sandbox: true` | Test code safely in isolation | Running potentially risky operations |
| `fetch-chunk` | Retrieve remaining chunks from a `changeMode` response | `changeMode` response indicates more chunks available |
| [FILL IN PROJECT SPECIFIC TOOLS HERE] | | |

### `brainstorm` Parameters

The `brainstorm` tool supports structured ideation. Use these parameters to get better results:

| Parameter | Values | When to Use |
|-----------|--------|-------------|
| `methodology` | `divergent`, `convergent`, `scamper`, `design-thinking`, `lateral`, `auto` | `auto` is default. Use `convergent` to refine existing ideas, `scamper` for systematic variations, `lateral` for creative leaps |
| `domain` | `software`, `business`, `creative`, `research`, `product`, `marketing` | Set this to get domain-appropriate ideas |
| `constraints` | Free text | Describe budget, time, technical, or other limitations |
| `existingContext` | Free text | Provide background, previous attempts, current state |
| `ideaCount` | Number (default 12) | Reduce for focused output, increase for breadth |
| `includeAnalysis` | Boolean (default true) | Set false if you just want raw ideas without feasibility analysis |

### `changeMode` and `fetch-chunk` Workflow

When you need Gemini to propose specific code edits:

1. Call `ask-gemini` with `changeMode: true` and describe the changes needed
2. The response may be chunked — check for a `chunkCacheKey` in the result
3. If chunked, call `fetch-chunk` with the `cacheKey` and `chunkIndex` to retrieve each remaining chunk
4. Apply the suggested edits using your Edit tool

This is useful when you want Gemini to draft the actual code changes rather than just describe them.

## Workflows

### Plan Review

Before presenting any plan to the user:
1. Draft the plan
2. Ask Gemini to review it using `ask-gemini` with a prompt like: `"Review this implementation plan for [feature]. Check for gaps, risks, and better approaches."`
3. Incorporate feedback
4. Present the refined plan to the user

### Validating Before Pushing Back

When you think user instructions are unclear or misguided:
1. Ask Gemini using `ask-gemini` with a prompt like: `"The user wants X. I think Y would be better because Z. Am I right to push back?"`
2. If validated, raise your concern constructively with the user
3. Propose the alternative approach

### Code Change Review

After implementing changes, before presenting to the user:
1. Call `ask-gemini` with `@` references to the changed files
2. Prompt: `"@src/changed-file.ts I just made these changes to [describe goal]. Review for bugs, edge cases, and improvements."`
3. Fix any issues found before presenting to the user

[FILL IN PROJECT SPECIFIC WORKFLOWS HERE]

## Examples

```
# Review a plan before presenting
ask-gemini prompt: "Review this plan for implementing real-time notifications. Am I missing any edge cases or better approaches?"

# Code review with file context
ask-gemini prompt: "@src/auth/login.ts Review this authentication flow for security issues and edge cases."

# Multi-file review
ask-gemini prompt: "@src/api/users.ts @src/models/user.ts @src/types/user.ts Are these types consistent across the API layer and model?"

# Get structured edit suggestions
ask-gemini prompt: "@src/api/users.ts Refactor the error handling to be consistent" changeMode: true
# Then if response is chunked:
fetch-chunk cacheKey: "<key from response>" chunkIndex: 2

# Brainstorm with constraints
brainstorm prompt: "How should we handle rate limiting for this API?" domain: "software" constraints: "Must work with existing Redis setup, <100ms overhead" methodology: "convergent"

# Quick sanity check
ask-gemini prompt: "@src/utils/parse.ts Is this regex safe against ReDoS attacks?"
```

[FILL IN MORE EXAMPLES HERE]
