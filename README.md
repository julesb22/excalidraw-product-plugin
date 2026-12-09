# Excalidraw Team OS

The catalog of Claude Code plugins for the forked Excalidraw project: one plugin per team.

| Team | Plugin | What it holds |
| --- | --- | --- |
| Product | [`excalidraw-product`](plugins/product/) | Bug triage, bug fixing with review, feature prioritization (RICE) and persona-tested prototypes. |
| Marketing | [`excalidraw-marketing`](plugins/marketing/) | Blog post drafts written from the teacher persona's point of view (`persona-blog-post-writer`). |
| Sales | [`excalidraw-sales`](plugins/sales/) | Nothing yet. |

## Install

In Claude Code, add the catalog once:

```
/plugin marketplace add julesb22/excalidraw-team-os-plugin
```

Then install your team's plugin:

```
/plugin install excalidraw-product@excalidraw-team-os-plugin
/plugin install excalidraw-marketing@excalidraw-team-os-plugin
/plugin install excalidraw-sales@excalidraw-team-os-plugin
```

Each plugin's README lists what it contains and what it needs.
