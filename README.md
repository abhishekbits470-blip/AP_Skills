# AP Skills

Reusable agent skills created by Abhishek Prabhakar.

## Skills

| Skill | Path | Use |
| --- | --- | --- |
| `humanizer` | `skills/humanizer/` | Edits AI-assisted English prose for clarity, voice, and semantic preservation while rejecting detector-evasion and disclosure-bypass requests. |

## Install Locally For Codex

Copy a skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/humanizer ~/.codex/skills/humanizer
```

Restart Codex after installing so the skill metadata is loaded.

## Structure

```text
skills/
  humanizer/
    SKILL.md
    references/
    evals/
```

Each skill is self-contained. `SKILL.md` is the entry point; bundled references and evals live beside it.
