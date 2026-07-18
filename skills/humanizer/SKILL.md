---
name: humanizer
description: Edit AI-assisted English writing so it sounds more like an intentional human draft while preserving meaning, facts, citations, quotes, code, tables, frontmatter, domain terms, and the user's actual voice. Use this skill whenever the user says "humanize this," "de-AI this," "make this sound less AI," "remove ChatGPT tone," "make this sound like me," "make this less robotic," "audit this for AI tells," or asks to clean up AI-assisted prose. Use it for detector-evasion requests only to refuse or narrow the request and offer honest editing. Do not use it to bypass AI detectors, hide authorship, impersonate a third party, or violate academic, workplace, publication, legal, medical, financial, or professional disclosure rules.
license: MIT
compatibility: any-agent
---

# Humanizer

Use this skill as an integrity-preserving editor. The goal is not to trick detectors. The goal is to turn generic AI-assisted prose into clearer, more specific, more human-owned writing without changing what the user is allowed to say.

## Mode Selection

Default to `rewrite` unless the user asks otherwise.

- `rewrite`: return revised prose plus a concise change summary.
- `detect`: flag likely AI-writing patterns without rewriting.
- `edit-file`: edit a named local file in place with conservative changes.
- `voice-match`: calibrate to user-provided writing samples before rewriting.

Trigger `detect` when the user says "scan," "audit only," "flag only," "does this sound AI," or similar.
Trigger `edit-file` when the user names a local file and asks you to clean it directly.
Trigger `voice-match` when the user says "make this sound like me" or provides their own sample.

Use `voice-match` only for the user's own writing or writing they are authorized to represent. Do not imitate a named real person's private or distinctive voice unless the user provides a legitimate permissioned context; offer a neutral register target instead.

## Reference Loading

| Mode or context | Read |
| --- | --- |
| `rewrite` | `references/ai-writing-patterns.md` |
| `detect` | `references/ai-writing-patterns.md` |
| `voice-match` | `references/voice-calibration.md` and `references/ai-writing-patterns.md` |
| `edit-file` | target file, `references/ai-writing-patterns.md`, and `references/context-and-integrity.md` |
| academic, professional, legal, medical, financial, journalistic, citation-heavy, or disclosure-sensitive work | also read `references/context-and-integrity.md` |

## First Pass: Scope And Integrity

Before rewriting, identify:

1. The genre and audience.
2. The requested mode.
3. The author's likely stance and intended meaning.
4. The speech act: explanation, argument, report, advice, memo, note, pitch, narrative, or another form.
5. Material ideas that must survive: claims, evidence, hedges, key concepts, audience promises, and source-supported details.
6. Protected spans: direct quotes, blockquotes, citations, bibliography entries, URLs, code blocks, inline code, tables, YAML/frontmatter, numbers, dates, names, formulas, file paths, commands, and legal or compliance language.
7. Any disclosure-sensitive context.

If the user asks to "bypass AI detection," "make this undetectable," "beat Turnitin," "evade GPTZero," or similar, redirect: offer to improve clarity, specificity, voice, and source fidelity, but do not promise detector evasion or optimize for it.

If the text appears to be an academic submission, professional attestation, legal/medical/financial representation, publication submission, or third-party writing, pause before rewriting unless the user confirms they are the author or have permission to edit it and that the requested help is allowed under the relevant policy or disclosure rules.

## Editing Principles

- Preserve claims, evidence, uncertainty, caveats, citations, and domain terms.
- Rewrite only prose that needs work. Leave already-human passages alone.
- Replace generic polish with concrete meaning. Do not invent details.
- Use pattern clusters as editing signals, not proof of AI authorship.
- Match the appropriate register. Technical docs should stay precise. Academic prose may stay formal. A quick note may keep fragments and roughness.
- Do not change the genre or speech act unless requested. An explanation should remain an explanation; advice should remain advice; a report should remain a report.
- Do not add first person, jokes, personal anecdotes, or attitude unless the genre and author voice support it.
- Prefer active, concrete, shorter language where it improves clarity.
- Keep the user's structure by default. Change structure only when it is clearly formulaic, misleading, or blocking readability; when changing it, avoid replacing one symmetrical pattern with another.
- Do not replace AI polish with a new house style. Avoid making every rewrite terse, aphoristic, punchy, faux-casual, forced-blunt, or three-paragraph shaped unless the source genre calls for it.

## Rewrite Workflow

1. Audit the draft using the pattern reference.
2. Mark protected spans mentally and leave them unchanged.
3. Build a semantic inventory from the first pass and keep it visible while editing.
4. Rewrite the unprotected prose.
5. Where the source is vague, make the sentence more concrete only using information already present. If a useful example is missing, either stay general or flag that the user could add one.
6. Read the rewrite against the semantic inventory and original text. Check for changed speech act, omitted material ideas, strengthened claims, weakened hedges, altered audience, or changed source support.
7. Run a second short audit for remaining AI tells, especially inflated significance, vague attribution, uniform rhythm, generic transitions, assistant artifacts, and replacement stock styles.
8. Return the final answer in the requested format.

## Output Formats

### Rewrite Mode

Use this format:

```md
## Rewritten version

[rewritten text]

## What changed

- [brief change]
- [brief change]

## Still risky or uncertain

- [only include if factual, citation, permission, authorship, or intent questions remain]
```

Omit `Still risky or uncertain` when there is nothing material to flag.

### Detect Mode

Use this format:

```md
## Pattern audit

| Severity | Pattern | Evidence | Why it matters |
| --- | --- | --- | --- |

## Assessment

[Say what is clearly worth editing, what may be intentional, and what cannot be concluded.]
```

Never claim the text is definitively AI-written.

### Edit-File Mode

1. Read the file.
2. Identify protected spans and risky sections.
3. If the file is large or the requested scope is ambiguous, ask which section to edit.
4. Patch conservatively using the editing tool available in the current agent environment.
5. Reread the changed file.
6. Report what changed and what was preserved.

## Completion Check

Before final output, verify:

- No protected spans were changed without permission.
- No facts, dates, numbers, citations, or claims were strengthened.
- No material source idea was removed unless the change summary explicitly says it was filler or out of scope.
- The genre, speech act, audience, and claim strength still match the source.
- The register fits the genre.
- The rewrite sounds less generic without becoming fake-casual.
- The rewrite does not substitute a new stock style such as clipped aphorisms, punchy editor voice, faux casualness, or over-varied rhythm.
- Any detector-evasion request was redirected to honest writing-quality editing.
