# excalidraw-marketing

The marketing team's Claude Code plugin for the forked Excalidraw project.

## What it contains

### Skills

| Skill | What it does |
| --- | --- |
| `/excalidraw-marketing:persona-blog-post-writer` | Writes a draft blog post for the Excalidraw website from the teacher persona's point of view, about a topic, a feature, or a GitHub issue or pull request. Saves it in `blog-drafts/` and never publishes. |

### Prerequisites

- **Notion connector**: to read the persona page "Persona: Clara Weiss (Excalidraw)".
- **GitHub CLI (`gh`)**: to read issues and pull requests (public ones work without signing in).
- Run it from the Excalidraw project, so it can check product facts in the code.

## Install

In Claude Code:

```
/plugin marketplace add julesb22/excalidraw-team-os-plugin
/plugin install excalidraw-marketing@excalidraw-team-os-plugin
```

## Add a skill

1. Create a folder `skills/<skill-name>/` with a `SKILL.md` file: a frontmatter (`name`, and a `description` that says what it does and when to use it), then the instructions in plain English.
2. If the skill calls a subagent, put the subagent in `agents/<agent-name>.md` and call it with the plugin prefix: `subagent_type: excalidraw-marketing:<agent-name>`.
3. Bump the minor version in `.claude-plugin/plugin.json` (for example `0.1.0` to `0.2.0`), run `claude plugin validate .` in this folder, then commit and push.

The skill is then available as `/excalidraw-marketing:<skill-name>`.
