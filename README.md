# excalidraw-product

A Claude Code plugin with the product team's agents and skills for the forked Excalidraw project.

## What it contains

### Skills

| Skill | What it does |
| --- | --- |
| `/excalidraw-product:bug-triage` | Reproduces a bug with a failing test (bug-reproducer), then analyzes it (bug-analyst). |
| `/excalidraw-product:bug-fix` | Fixes a bug (bug-fixer), has the fix reviewed (fix-reviewer), then opens a pull request on the project's origin repository. |
| `/excalidraw-product:feature-prototype` | Builds a prototype (prototype-builder) and has the teacher persona test it (persona-tester), in up to 3 rounds, recording each run in Notion. |
| `/excalidraw-product:feature-prioritizer` | Scores feature requests with RICE (rice-scorer), then says GO or NO-GO on the top one (impact-judge), before anyone starts a prototype. |

### Subagents

| Subagent | Role |
| --- | --- |
| `bug-reproducer` | Turns a bug report into one failing test. |
| `bug-analyst` | Finds the root cause, sizes the fix, recommends GO / LATER / NO-GO. |
| `bug-fixer` | Makes the smallest change that makes the failing test pass. |
| `fix-reviewer` | Reviews an uncommitted fix and approves it or requests changes. |
| `prototype-builder` | Builds a feature prototype in the app running at http://localhost:3001. |
| `persona-tester` | Tests the prototype as the teacher persona and answers YES or NO, with a video. |
| `rice-scorer` | Scores feature requests with RICE on fixed scales, with a written assumption under every score. |
| `impact-judge` | Checks the top request's scores against the issue and the code, and says GO or NO-GO. |

## Install

In Claude Code, opened from the project:

```
/plugin marketplace add julesb22/excalidraw-product-plugin
/plugin install excalidraw-product@excalidraw-product-plugin
```

## Prerequisites

### MCP servers and connectors

- **Playwright MCP**: used by `persona-tester` to drive the browser and record videos (from the project's `.mcp.json` or the Playwright plugin).
- **Notion connector**: used by `persona-tester` (persona page), `feature-prototype` (Prototype runs database) and `bug-fix` / `bug-fixer` / `fix-reviewer` (Notion tickets).
- **Slack connector** (optional): used by `bug-fix` to reply in a bug's thread.
- **GitHub CLI (`gh`)**, signed in: used to read issues and open pull requests.

### Files that stay in the project

These are not part of the plugin and must exist in the project repository:

- `.mcp.json`: declares the Playwright MCP server.
- `playwright-mcp.config.json`: Playwright MCP configuration (video recording to `.playwright-mcp/videos/`).
- `.claude/settings.json`: the project's permissions and settings.
