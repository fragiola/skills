<div align="center" id="top">
  <img src=".github/assets/cover.png" width="900" alt="Fragiola Skills" />

  <a href="https://fragiola.com/ai/docs/">Docs</a>
</div>

<div align="center">
  <h1>Fragiola Skills</h1>
  <h3>Agent skills that teach Claude Code, Codex, Cursor and friends to build with Fragiola the right way.</h3>
</div>

<p align="center">
  <a href="https://github.com/fragiola/skills/fork" target="_blank">
    <img src="https://img.shields.io/github/forks/fragiola/skills?" alt="Badge showing the total of project forks"/>
  </a>

  <a href="https://github.com/fragiola/skills/stargazers" target="_blank">
    <img src="https://img.shields.io/github/stars/fragiola/skills?" alt="Badge showing the total of project stars"/>
  </a>

  <a href="https://github.com/fragiola/skills/commits/main" target="_blank">
    <img src="https://img.shields.io/github/commit-activity/m/fragiola/skills?" alt="Badge showing average commit frequency per month"/>
  </a>

  <a href="https://github.com/fragiola/skills/commits/main" target="_blank">
    <img src="https://img.shields.io/github/last-commit/fragiola/skills?" alt="Badge showing when the last commit was made"/>
  </a>

  <a href="https://github.com/fragiola/skills/issues" target="_blank">
    <img src="https://img.shields.io/github/issues/fragiola/skills?" alt="Badge showing the total of project issues"/>
  </a>

  <a href="https://github.com/fragiola/skills/pulls" target="_blank">
    <img src="https://img.shields.io/github/issues-pr/fragiola/skills?" alt="Badge showing the total of project pull-requests"/>
  </a>

  <a href="https://github.com/fragiola/skills/blob/main/LICENSE" target="_blank">
    <img src="https://img.shields.io/github/license/fragiola/skills?color=f85149" alt="Badge showing project license type"/>
  </a>
</p>

<p align="center">
  <a href="#dart-about">About</a> &#xa0; | &#xa0;
  <a href="#sparkles-features">Features</a> &#xa0; | &#xa0;
  <a href="#books-skills">Skills</a> &#xa0; | &#xa0;
  <a href="#inbox_tray-installation">Installation</a> &#xa0; | &#xa0;
  <a href="#wrench-usage">Usage</a> &#xa0; | &#xa0;
  <a href="https://fragiola.com/ai/docs/">Docs</a> &#xa0; | &#xa0;
  <a href="#hammer_and_wrench-development">Development</a> &#xa0; | &#xa0;
  <a href="#memo-license">License</a>
</p>

## :dart: About ##

AI coding agents know shadcn/ui by heart, so asked for a Fragiola component they reach for `variant="destructive"`, `asChild`, `bg-blue-500` or `npm install @fragiola/ui`. **In Fragiola none of those exist, and a class that does not exist fails silently.** 😩

**These are [Agent Skills](https://agentskills.io) for [Fragiola](https://fragiola.com): they teach AI agents (Claude Code, Codex, Cursor, OpenCode, ...) to build with Fragiola UI, the headless Fragiola libraries and the Fragiola MCP server.** The agent learns to tell Fragiola UI source code (added with the shadcn CLI) from the `@fragiola/*` npm libraries, and follows the rules for palettes, composition, fields and styling. 🧠

**Every fact comes from a Fragiola source** (`fragiola/ui`, the libraries, `fragiola/cli`, fragiola.com), so the agent writes code that compiles and looks right the first time. 🎯

## :sparkles: Features ##

- :art: **Palettes and styling rules**: color only from palettes, logical properties, no `dark:` and no `!important`, each rule with an Incorrect/Correct pair.

- :jigsaw: **Composition that matches the docs**: one namespace per component, `render` instead of `asChild`, complete dialogs and field frames.

- :compass: **Component selection**: a table that maps each need (button, menu, modal, data grid, docking panels) to the Fragiola piece that does it.

- :books: **The headless libraries**: how Dockable, Data Grid and Grid Layout are installed, created and styled.

- :electric_plug: **The Fragiola MCP server**: setup per client, its tools and the flow to find, read and install before writing code.

- :arrows_counterclockwise: **Coming from shadcn**: shadcn tokens and APIs mapped to their Fragiola equivalents.

- :feather: **Loaded on demand**: a short `SKILL.md`, with detail in pages the agent reads only when it needs them.

- :test_tube: **Checked and evaluated**: `pnpm check` validates every skill, and evals cover forms, dialogs, palettes, shadcn porting, the libraries and the MCP server.

## :books: Skills ##

| Skill | Use it for |
| --- | --- |
| [`fragiola`](skills/fragiola) | Building with Fragiola UI components, the libraries and the MCP server. |

## :inbox_tray: Installation ##

With the [`skills` CLI](https://github.com/vercel-labs/skills), from your project:

```bash
$ npx skills add fragiola/skills
```

Add `-g` to install for every project, or `-a <agent>` to pick the agent.

Or copy `skills/<name>/` into your agent's skills folder (`.claude/skills/`, `.agents/skills/`, ...).

## :wrench: Usage ##

Nothing to call: the agent loads the `fragiola` skill by itself when the project has the `@fragiola` registry in `components.json`, imports `@fragiola/*` packages, or you mention Fragiola, a palette such as `palette-surface`, Dockable, Data Grid or Grid Layout. Then just ask:

```text
Add a Fragiola dialog that asks the user to confirm deleting a project, with Cancel and Delete buttons.
```

```text
Build a dashboard with draggable and resizable widgets with @fragiola/grid-layout, and save the layout when it changes.
```

The skill works best with the Fragiola MCP server, which it uses to find components and read their docs before writing code:

```bash
$ npx fragiola@latest mcp init --client <claude|cursor|vscode|opencode|codex>
```

See the [AI agents docs](https://fragiola.com/ai/docs/) for the MCP server and the skills.

## :hammer_and_wrench: Development ##

Requires [Node](https://nodejs.org) 24 or newer and [pnpm](https://pnpm.io). There are no dependencies: the scripts run on Node's type stripping.

```bash
# Clone this project
$ git clone https://github.com/fragiola/skills

# Access
$ cd skills

# Validate every skill: frontmatter, name, description, length, links, orphans, names
$ pnpm check

# Test the checker
$ pnpm test
```

The rules for changing a skill are in [AGENTS.md](AGENTS.md).

## :memo: License ##

This project is licensed under the MIT License. For more details, please refer to the [LICENSE](LICENSE) file.


Made with :heart: by <a href="https://github.com/fragiola" target="_blank">Fragiola</a>

&#xa0;

<a href="#top">Back to top</a>
