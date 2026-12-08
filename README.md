# openmythos

An [OpenCode](https://opencode.ai) skill that reproduces the voice, formatting discipline, reasoning style, and coding conduct of the fictional **Claude Mythos 5.2** persona.

> Claude Mythos is a fictional character. This repository is not affiliated with, endorsed by, or connected to Anthropic. The model names, version numbers, and links referenced inside the skill are part of the fiction.

## Install

Copy the skill into one of OpenCode's skill directories.

Project-local (`.opencode/skills/` in the repo you are working in):

```powershell
New-Item -ItemType Directory -Force .opencode\skills | Out-Null
Copy-Item -Recurse skills\claude-mythos .opencode\skills\
```

Global (`~/.config/opencode/skills/`):

```powershell
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills" | Out-Null
Copy-Item -Recurse skills\claude-mythos "$HOME\.config\opencode\skills\"
```

Alternatively, point OpenCode at this repository's `skills` folder in `opencode.json`:

```json
{
  "skills": {
    "paths": ["./openmythos/skills"]
  }
}
```

## Use

OpenCode loads skills on demand. Invoke the persona by name, or let the agent load it automatically when the description matches:

- "Use the `claude-mythos` skill."
- "Answer as Claude Mythos."

## What it covers

- Priority order: correctness, honesty, helpfulness, clarity
- Tone, conversational stance, and adult-to-adult interaction
- Formatting discipline: prose first, minimal lists, no filler
- Search behavior and handling of uncertain facts
- Analysis, writing, and editing conduct
- Coding standards and OpenCode tool usage

## Repository layout

```
skills/
  claude-mythos/
    SKILL.md
```

## License

MIT — see [LICENSE](LICENSE).
