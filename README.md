# asd-ste100-skill

Write and review technical text in **ASD-STE100 Simplified Technical English** (STE) with an AI coding agent or chat assistant.

- **Single source of truth:** [`skills/asd-ste100/SKILL.md`](skills/asd-ste100/SKILL.md). It uses the Agent Skills format: a YAML header plus Markdown.
- **Not affiliated with ASD.** The official STE dictionary is not included because it is copyrighted. Check results against the current issue at <https://www.asd-ste100.org>.
- **Verify the rules.** The numeric limits (for example 20 and 25 words per sentence) and the tense list were written from memory of the specification. Compare them with the official issue before you rely on them.

## Quick start

| Your tool | Easiest way |
|---|---|
| Claude Code | [Plugin install](#claude-code) |
| Claude.ai / Claude Desktop | [Upload a zip](#claudeai--claude-desktop) |
| Codex CLI | [Copy the skill to `.agents/skills`](#codex-cli) |
| Gemini CLI | [Copy the skill to `.gemini/skills`](#gemini-cli) |
| GitHub Copilot | [Copy the skill to `.github/skills`](#github-copilot) |
| Cursor | [Use `AGENTS.md` or a rule](#cursor) |
| ChatGPT, Gemini app, other chat | [Paste `prompt.md`](#any-chat-interface) |

Every install below copies or points to the same folder: `skills/asd-ste100/`. First get the repo:

```
git clone https://github.com/Bhllcoder1/asd-ste100-skill
```

## Per-project or global

- **Per project:** put the skill (or the instruction file) inside the project. Only that project uses it. Teammates get it when you commit it.
- **Global:** put it in your user-level folder. Every project on your machine can use it.

## Claude Code

Plugin (the marketplace manifest in this repo has not been tested on every Claude Code version):

```
/plugin marketplace add Bhllcoder1/asd-ste100-skill
/plugin install asd-ste100@asd-ste100-skill
```

Manual copy:

| Scope | Command |
|---|---|
| Global | `cp -r asd-ste100-skill/skills/asd-ste100 ~/.claude/skills/` |
| Project | `cp -r asd-ste100-skill/skills/asd-ste100 <your-project>/.claude/skills/` |

## Claude.ai / Claude Desktop

1. Zip the `skills/asd-ste100` folder. The zip must contain the `asd-ste100/` folder with `SKILL.md` inside it.
2. Upload the zip in **Settings > Capabilities > Skills**. The menu names can change between releases.

## Codex CLI

Codex reads skills from `.agents/skills`, not from `.codex/skills`.

| Scope | Command |
|---|---|
| Global | `cp -r asd-ste100-skill/skills/asd-ste100 ~/.agents/skills/` |
| Project | `cp -r asd-ste100-skill/skills/asd-ste100 <your-project>/.agents/skills/` |

Alternative: Codex reads `AGENTS.md`. Copy this repo's `AGENTS.md` and `skills/` folder into your project. For a global instruction file, Codex documents `~/.codex/AGENTS.md`. A GitHub issue reported that one version did not load it, so test your version.

## Gemini CLI

Gemini CLI supports skills in recent versions (one source recommends v0.26.0 or later). Run `/skills` in the CLI to check.

| Scope | Command |
|---|---|
| Global | `cp -r asd-ste100-skill/skills/asd-ste100 ~/.gemini/skills/` (the alias `~/.agents/skills/` also works) |
| Project | `cp -r asd-ste100-skill/skills/asd-ste100 <your-project>/.gemini/skills/` |

Alternative: Gemini CLI loads `GEMINI.md` files. Use this repo's `GEMINI.md` in a project, or add its text to `~/.gemini/GEMINI.md` for global use. Then the `skills/` folder must be in the project too, because `GEMINI.md` points to it.

## GitHub Copilot

| Scope | Command |
|---|---|
| Project skill | `cp -r asd-ste100-skill/skills/asd-ste100 <your-project>/.github/skills/` |
| Project instructions | Use `.github/copilot-instructions.md` or `AGENTS.md` from this repo, plus the `skills/` folder |

Support differs by Copilot feature. For example, Copilot code review supports only some of these file types. See the [GitHub support table](https://docs.github.com/en/copilot/reference/custom-instructions-support).

## Cursor

Cursor reads `AGENTS.md` in the project root and `.mdc` rules in `.cursor/rules/`.

- Copy `AGENTS.md`, `.cursor/rules/asd-ste100.mdc`, and the `skills/` folder into your project.
- For global use, add the content of [`prompt.md`](prompt.md) to Cursor **User Rules** in settings.

## Any chat interface

For ChatGPT, the Gemini app, or any assistant that cannot read files:

1. Paste the full text of [`prompt.md`](prompt.md) at the start of the chat.
2. Then send the text you want written or checked.

## The `/asd` command

Type `/asd` followed by your text. The agent writes STE in English and adds a translation in your language.

| Tool | How to call it | Files in this repo |
|---|---|---|
| Claude Code (plugin) | `/asd` (also `/asd-ste100`, or `/asd-ste100:asd` in full form) | `commands/asd.md` |
| Claude Code (manual) | `/asd` | Copy `.claude/commands/asd.md` to `~/.claude/commands/` (global) or your project's `.claude/commands/` |
| Gemini CLI | `/asd` | Copy `.gemini/commands/asd.toml` to `~/.gemini/commands/` (global) or your project's `.gemini/commands/`. Run `/commands reload` if the CLI is open. |
| Cursor | `/asd` | Copy `.cursor/commands/asd.md` to your project's `.cursor/commands/`. User-level commands were reported not to work. |
| GitHub Copilot (VS Code, Visual Studio, JetBrains) | `/asd` | Copy `.github/prompts/asd.prompt.md` to your project. Copilot prompt files do not exist in every Copilot surface. |
| Codex CLI | No `/asd`. Codex custom prompts are deprecated. Call the skill by name (for example `$asd-ste100`) or just ask for STE. | None |
| Claude.ai / Claude Desktop, ChatGPT, other chat | No slash commands for this skill. Ask for STE in your message. | None |

Only the Claude Code plugin path was tested (`/asd` and `/asd-ste100`). The other files follow each tool's documented format, but I did not run those tools.

The Gemini, Cursor, and Copilot command files point to `skills/asd-ste100/SKILL.md`. Keep the `skills/` folder in the same project.

## Files in this repo

| File | Purpose |
|---|---|
| `skills/asd-ste100/SKILL.md` | The skill (single source of truth) |
| `prompt.md` | Same rules without the YAML header, for pasting |
| `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.cursor/rules/asd-ste100.mdc` | Short files that point agents to the skill |
| `commands/`, `.claude/commands/`, `.gemini/commands/`, `.cursor/commands/`, `.github/prompts/` | The `/asd` command for each tool |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |

## Maintenance

Edit only `skills/asd-ste100/SKILL.md`. Then regenerate `prompt.md`:

```
awk 'BEGIN{f=0} /^---$/ && f<2 {f++; next} f>=2{print}' skills/asd-ste100/SKILL.md > prompt.md
```

## Sources for the install paths

Checked in search results, not by running each tool:

- [Gemini CLI skills](https://geminicli.com/docs/cli/skills/) and [GEMINI.md](https://google-gemini.github.io/gemini-cli/docs/cli/gemini-md.html)
- [Codex skills](https://developers.openai.com/codex/skills) and [Codex customization](https://developers.openai.com/codex/concepts/customization)
- [Cursor rules](https://cursor.com/docs/rules)
- [Gemini CLI custom commands](https://geminicli.com/docs/cli/custom-commands), [Cursor commands](https://docs.cursor.com/en/agent/chat/commands), [Codex custom prompts](https://developers.openai.com/codex/custom-prompts), [Copilot prompt files](https://code.visualstudio.com/docs/agent-customization/prompt-files)
- [GitHub Copilot customization cheat sheet](https://docs.github.com/en/copilot/reference/customization-cheat-sheet)

## License

MIT
