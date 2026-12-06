# asd-ste100-skill

Write and review technical text in **ASD-STE100 Simplified Technical English**.

- Single source of truth: [`skills/asd-ste100/SKILL.md`](skills/asd-ste100/SKILL.md) (open Agent Skills format: YAML header + Markdown).
- Not affiliated with ASD. The official dictionary is not included and is copyrighted. Check results against the current issue at https://www.asd-ste100.org.
- The numeric limits and tense list were written from memory of the spec. Verify them against the official issue.

## Install

### Claude Code
Plugin (not tested on every version):
```
/plugin marketplace add Bhllcoder1/asd-ste100-skill
/plugin install asd-ste100@asd-ste100-skill
```
Or copy the skill folder:
```
git clone https://github.com/Bhllcoder1/asd-ste100-skill
cp -r asd-ste100-skill/skills/asd-ste100 ~/.claude/skills/
```

### Claude.ai / Claude Desktop
Zip the `skills/asd-ste100` folder (the zip must contain the `asd-ste100/` folder with `SKILL.md` inside). Upload it in Settings > Capabilities > Skills.

### Other agents that support `SKILL.md` (for example Codex, Gemini CLI)
Copy `skills/asd-ste100` into the skills folder your tool uses. Check your tool's docs for the path.

### Agents that read instruction files
Clone the repo into your project. These files point to the skill: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.cursor/rules/asd-ste100.mdc`.

### Any chat (ChatGPT, Gemini, and others)
Paste the contents of [`prompt.md`](prompt.md) at the start of the chat, then send your text.

## Maintenance
Edit only `skills/asd-ste100/SKILL.md`. Then regenerate `prompt.md`:
```
awk 'BEGIN{f=0} /^---$/ && f<2 {f++; next} f>=2{print}' skills/asd-ste100/SKILL.md > prompt.md
```

## License
MIT
