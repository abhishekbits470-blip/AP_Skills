# AP Skills

Reusable agent skills created by Abhishek Prabhakar.

## Skills

| Skill | Path | Use |
| --- | --- | --- |
| `humanizer` | `skills/humanizer/` | Self-contained editing-integrity skill for making AI-assisted English prose clearer, more natural, and more voice-faithful while rejecting detector-evasion and disclosure-bypass requests. |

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

Each skill is self-contained. `SKILL.md` is the entry point and should contain the full operating guidance. Bundled references and evals may live beside it, but private source material, local research notes, and run artifacts are not published here.
