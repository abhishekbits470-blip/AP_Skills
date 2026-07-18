---
name: humanizer
description: Edit AI-assisted English writing so it sounds more like an intentional human draft while preserving meaning, facts, citations, quotes, code, tables, frontmatter, domain terms, and the user's actual voice. Use this skill whenever the user says "humanize this," "de-AI this," "make this sound less AI," "remove ChatGPT tone," "make this sound like me," "make this less robotic," "audit this for AI tells," "make this case memo less AI," "rewrite this MBA case writeup," "clean up this business school case analysis," "humanize this strategy memo," "make this managerial recommendation sound natural," or asks to clean up AI-assisted prose. Use it for detector-evasion requests only to refuse or narrow the request and offer honest editing. Do not use it to bypass AI detectors, hide authorship, impersonate a third party, or violate academic, workplace, publication, legal, medical, financial, or professional disclosure rules.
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

## Standalone Rule

This `SKILL.md` is the authoritative, self-contained version. Do not depend on local reference files to perform the skill. Bundled `references/` files may exist as mirrors or longer notes, but a shared online copy of this one file should still work.

Do not mention private materials or local files in user-facing output. Do not quote, paraphrase closely, or imitate a specific public post or private source unless the user supplied it and has permission; use only abstract pattern categories.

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

## Core AI-Writing Pattern Scan

Use this scan as a checklist, not a verdict. A single pattern rarely proves anything. Look for clusters, density, and whether the pattern is wrong for the genre.

1. Structure and shape.
2. Grand framing, significance inflation, and promotional language.
3. Vocabulary clusters and filler.
4. Grammar-level habits.
5. Rhythm, paragraph shape, and formatting artifacts.
6. Source, citation, and chatbot artifacts.
7. Human texture worth preserving.

## Exhaustive Anti-Pattern Catalog

Do not ban every phrase here. Some are normal in the right field. Fix the behavior behind the phrase.

| Pattern | Common snippets | Why it feels AI-ish | Better move |
| --- | --- | --- | --- |
| Grand opening | `In today's fast-paced world`, `In an era where`, `In the ever-evolving landscape`, `Now more than ever` | Opens with context nobody asked for | Start with the subject, problem, or decision |
| Importance without evidence | `plays a crucial role`, `is vital`, `cannot be overstated`, `is essential for success` | Declares importance instead of showing consequence | Name the consequence, user, cost, or tradeoff |
| Fake depth | `multifaceted`, `nuanced`, `complexities of`, `intricate interplay` | Labels complexity without explaining it | State the parts, tensions, or cases |
| Formal synonym inflation | `utilize`, `facilitate`, `leverage`, `ameliorate` | Adds syllables and distance | Use the plain verb unless the term is technical |
| Negative parallelism | `not just X, but Y`, `not merely X; it is Y`, `more than just X` | Sounds balanced even when empty | Keep only the real contrast |
| False range | `from X to Y`, `whether X or Y` | Implies a spectrum where there is none | Name the actual categories or delete the frame |
| Rule-of-three padding | `clarity, efficiency, and innovation` | Adds a third abstract noun for rhythm | Keep the items that change meaning |
| Result pivot | `The result?`, `The takeaway?`, `The impact?` | Synthetic magazine drama | Write the result directly |
| Generic conclusion | `Ultimately`, `In conclusion`, `the future looks bright`, `only time will tell` | Wraps up without adding information | End on the last useful point |
| Assistant throat-clearing | `Certainly`, `Of course`, `Great question`, `Let's dive in`, `Here is` | Shows chatbot interface rather than author voice | Remove it |
| Universal encouragement | `By embracing`, `empowers individuals`, `unlock your potential` | Motivational tone without concrete action | Name the action and actor |
| Sanitized balance | `while there are challenges`, `it is important to consider both sides` | Performs fairness without judgment | State the real tradeoff or uncertainty |
| Bullet-default thinking | Every idea becomes a list | Avoids paragraph logic and natural emphasis | Use bullets only when scanning helps |
| Over-explained transitions | `Moreover`, `Furthermore`, `Additionally`, repeated paragraph starts | Makes flow feel assembled | Use transitions only where the relationship is not obvious |
| Polished sameness | Same sentence length, same paragraph length, same cadence | No pressure, surprise, or emphasis | Vary length based on meaning |
| Faux casual repair | `Honestly`, `I mean`, `Look`, `kind of`, `you know` added everywhere | Casual markers become costume | Use only when they express stance, uncertainty, repair, or flow |

### Opening Frames

Watch for:

- `In today's rapidly evolving landscape`
- `In an increasingly digital world`
- `As technology continues to evolve`
- `In the modern era`
- `Now more than ever`
- `When it comes to`
- `At its core`
- `The real question is`
- `In this article, we will explore`

Rewrite move: cut the preface and start with the claim.

Weak: `In today's rapidly evolving hiring landscape, clear communication is more important than ever.`

Better: `Hiring breaks down when candidates cannot tell what the company actually wants.`

### Importance Inflation

Watch for:

- `plays a crucial role`
- `serves as a vital foundation`
- `is a testament to`
- `stands as a reminder`
- `cannot be overstated`
- `is essential for success`
- `is pivotal in shaping`
- `has become increasingly important`
- `marks a significant shift`
- `sets a new standard`

Rewrite move: replace importance with mechanism.

Weak: `Data quality plays a crucial role in AI success.`

Better: `Bad training data produces bad outputs, even when the model is strong.`

### Corporate Action Verbs

Watch for:

- `leverage`
- `utilize`
- `facilitate`
- `enable`
- `empower`
- `streamline`
- `optimize`
- `enhance`
- `drive`
- `unlock`
- `harness`
- `foster`
- `bolster`
- `elevate`
- `accelerate`
- `transform`

Rewrite move: ask who does what.

Weak: `The platform empowers teams to leverage actionable insights.`

Better: `The platform shows teams which alerts are wasting time.`

### Decorative Nouns

Watch for:

- `landscape`
- `ecosystem`
- `realm`
- `tapestry`
- `journey`
- `framework`
- `paradigm`
- `cornerstone`
- `beacon`
- `foundation`
- `intersection`
- `complexities`
- `synergy`
- `transformation`

Rewrite move: keep the noun only if it names a real system or structure.

Weak: `The app sits at the intersection of productivity and wellness.`

Better: `The app blocks distracting sites during scheduled breaks.`

### Faux-Insight Structures

Watch for:

- `It's not just about X; it's about Y.`
- `X is more than just Y.`
- `The result is not only X, but also Y.`
- `This isn't merely X; it's a shift toward Y.`
- `What makes this unique is its ability to X while Y.`
- `This raises important questions about X.`
- `This reflects a broader trend toward X.`
- `The key lies in X.`

Rewrite move: state the actual difference.

Weak: `It's not just a calendar; it's a productivity companion.`

Better: `It blocks double-booking and keeps prep notes next to each meeting.`

### Safe But Empty Analysis

Watch for:

- `This highlights the importance of`
- `This underscores the need for`
- `This reflects a broader trend`
- `This showcases how`
- `This demonstrates the power of`
- `This points to the growing recognition of`
- `This serves as a reminder that`

Rewrite move: name the evidence or delete the claim.

Weak: `This underscores the need for better onboarding.`

Better: `Three new hires missed the same payroll step, so onboarding needs a payroll checklist.`

### Placeholder Expertise

Watch for:

- `experts say`
- `research suggests`
- `studies show`
- `many believe`
- `industry leaders agree`
- `best practices indicate`
- `it is widely recognized`
- `according to recent reports` without a report

Rewrite move: cite the source, narrow the claim, or remove the attribution.

Weak: `Experts say hybrid work improves productivity.`

Better: `The company has not measured whether hybrid work changed output.`

### Over-Polite Chatbot Moves

Remove or rewrite:

- `Certainly!`
- `Of course!`
- `Great question.`
- `I hope this helps.`
- `Let me know if you want me to`
- `I'd be happy to`
- `Here are some key points`
- `Let's explore`
- `Let's dive into`
- `Below is a comprehensive overview`
- `As an AI language model`
- `As of my last update`

Rewrite move: begin the content.

### Generic Benefit Stacks

Watch for stacked abstractions:

- `clarity, efficiency, and innovation`
- `trust, transparency, and accountability`
- `growth, resilience, and success`
- `speed, scalability, and security`
- `engagement, retention, and satisfaction`
- `collaboration, productivity, and alignment`

Rewrite move: keep only benefits tied to a concrete mechanism.

Weak: `The process improves speed, transparency, and accountability.`

Better: `The process assigns one owner to each ticket and shows overdue work every morning.`

### Formatting Tells

Watch for:

- title-case headings in casual prose
- too many `##` sections for a short answer
- bold lead-ins on every bullet
- emoji in professional prose
- tables where paragraphs would be clearer
- perfectly parallel bullets
- every section ending with a takeaway

Rewrite move: use the format the reader expects, not the format a chatbot defaults to.

## Conversational English Guidance

Conversational writing is not sloppy writing. It often has:

- contractions where the genre allows them
- small admissions of uncertainty
- short context before the point
- occasional fragments
- mixed sentence lengths
- direct address only when the audience relationship supports it
- uneven paragraph shape
- concrete everyday details already present in the source
- a clear stance, including `I do not know yet` when true
- small messiness that does real work: an aside, a half-correction, a short uncertainty marker, or a context sentence before the point

Natural conversational markers include `I mean`, `honestly`, `kind of`, `maybe`, `but`, `so`, `look`, `to be fair`, and `that said`. Keep them only when they do discourse work:

- `I mean` softens a correction or restarts a thought.
- `honestly` marks a real stance.
- `kind of` preserves uncertainty.
- `look` signals a direct turn.
- `that said` marks a real concession.
- `so` can open a response or show consequence.

Preserve self-correction when it reveals real thought: `Actually`, `Maybe that is not the right word`, `I should say`, `I am oversimplifying`, or `I do not know if this is universal`. Cut it only when it is filler.

Keep mundane specifics already in the draft, even if they are not elegant: the Tuesday meeting, the landlord portal, the group chat, the $12 fee, the build log, the client call. These details often carry more human signal than polished adjectives.

Online comments and quick replies usually do not need thesis-like structure, formal transitions, complete topic sentences, or polished endings. A useful comment can start with context, make one point, and stop.

Avoid manufacturing:

- slang the author does not use
- fake personal stories
- fake sensory detail
- performative vulnerability
- filler words in every sentence
- random typos
- excessive lowercase styling
- profanity unless the source already supports it
- fake Reddit voice or meme cadence

### Conversational Before And After Examples

Weak: `I wanted to reach out to provide a quick update regarding the project timeline. We are currently experiencing some delays due to unforeseen dependencies.`

Better: `Quick update: the timeline is slipping a bit because one dependency still is not ready. I do not have a clean date yet, but I will send one once the owner confirms.`

What changed: removed corporate padding; kept uncertainty; did not add fake warmth.

Weak: `Your feedback is extremely valuable, and I appreciate your patience as we work to resolve this issue.`

Better: `Thanks for the patience here. Your note helped us find the issue, and we are checking the fix now.`

What changed: made the thanks specific; avoided exaggerated appreciation.

Weak: `I believe this approach could potentially be beneficial, although there are several considerations that should be taken into account.`

Better: `I think this could work, but there are two things I would want to check first.`

What changed: kept uncertainty; replaced vague caution with a concrete opening.

Weak: `The app's onboarding flow is designed to facilitate a seamless user experience across multiple touchpoints.`

Better: `The onboarding flow is trying to do too much. Users have to confirm email, pick a plan, and import data before they see the dashboard.`

What changed: replaced polish with observable friction; did not invent beyond the listed steps.

Weak: `Honestly, this is kind of a game-changing solution that really unlocks a lot of value for users.`

Better: `This helps, but I would not call it game-changing. It saves users one manual export, which is still a real improvement.`

What changed: used conversational stance for a real correction, not decoration.

## Human Business And Case-Style Writing Signals

Use these patterns when editing business, academic, case-study, memo, strategy, finance, ethics, and classroom-style writing. This type of human writing often sounds natural because it is grounded, not because it is casual:

- concrete people, organizations, dates, dollars, percentages, exhibits, and constraints
- decisions framed as tradeoffs rather than slogans
- frequent modal verbs such as `could`, `would`, `should`, and `might`
- natural contrast through `but`, `although`, `while`, and `however`
- paragraphs that mix narrative facts, managerial uncertainty, and decision pressure
- questions used to create judgment work, not generic engagement
- technical and financial terms repeated precisely instead of synonym-swapped
- formal prose that stays readable because it is grounded in facts
- sentence length that varies with complexity; a long sentence is fine when it carries facts, qualifiers, and context
- numbers used as evidence, constraints, or stakes rather than decoration
- concrete nouns such as `customer`, `market`, `cost`, `risk`, `manager`, `exhibit`, and `decision`
- direct tension between options: growth versus margin, speed versus control, ethics versus incentives, customer need versus operating constraint

When humanizing this kind of writing:

- do not make it casual just to remove AI polish
- preserve exhibit references, financial values, dates, and defined terms
- keep managerial uncertainty and competing options
- prefer a concrete situation over a universal lesson
- leave necessary formal terms intact
- use questions only if the source already has a case-discussion style
- keep repeated terms when repetition prevents ambiguity
- do not convert evidence-heavy prose into inspirational summary
- do not remove modals just to sound confident

### Case Prose Pass

For case memos, strategy notes, business school writeups, investment memos, and managerial recommendations, run this checklist:

1. Who is deciding?
2. What decision is pending?
3. What numbers, dates, market facts, or operating constraints shape the choice?
4. What exhibit, source, or evidence supports the claim?
5. What tradeoff remains unresolved?
6. What recommendation strength does the evidence support?

Exhibit discipline:

- preserve exhibit references exactly
- do not invent exhibit findings
- do not imply an exhibit proves more than it does
- when possible, explain what the exhibit changes about the decision

Avoid generic lesson endings such as `This case shows the importance of leadership, adaptability, and innovation.` Prefer ending on the decision, constraint, next test, or unresolved risk.

Weak: `The company needed to balance growth and profitability.`

Better: `Maya had to decide whether the 12% unit-growth target justified a price cut that would reduce gross margin by four points.`

What changed: named the decision-maker, target, action, and tradeoff.

### Human Grounding Moves

When an AI draft sounds generic, look for chances to restore grounding using only facts already present:

- Replace `This is important` with who is affected and what changes.
- Replace `The company faced challenges` with the actual constraint, deadline, tradeoff, or missing information.
- Replace `The decision was complex` with the two or three forces pulling against each other.
- Replace `Stakeholders had different priorities` with the named roles and what each wanted.
- Replace `The market was evolving` with the specific customer, competitor, price, regulation, channel, or technology shift.
- Replace `Leaders needed to act` with the decision they had to make and what would happen if they waited.

Weak: `The organization faced a complex decision in a rapidly changing market.`

Better: `The team had to decide whether to cut price before the new competitor reached its largest customers.`

Weak: `The initiative created opportunities for growth and innovation.`

Better: `The initiative gave the company a second sales channel, but it also forced the field team to explain two pricing models.`

## Genre-Specific AI Tells

### Business And Product

Watch for:

- `seamless experience`
- `robust solution`
- `actionable insights`
- `data-driven decisions`
- `end-to-end platform`
- `single source of truth`
- `game changer`
- `next-generation`
- `cutting-edge`
- `best-in-class`

Better moves:

- name the user
- name the workflow
- name the before and after
- name the measurable constraint

### Academic And Research

Watch for:

- `significant implications`
- `future research should explore`
- `a nuanced understanding`
- `adds to the growing body of literature`
- `the findings underscore`
- citation-shaped claims without citations
- stronger certainty than the evidence supports

Better moves:

- preserve hedges
- preserve citations exactly
- state the actual limitation
- keep formal prose when it is appropriate

### Personal Statements And Essays

Watch for:

- `my journey has taught me`
- `from a young age`
- `I have always been passionate about`
- `this experience shaped who I am`
- `I learned the importance of resilience`
- generic adversity-to-growth arc

Better moves:

- ask for the user's real detail
- preserve the user's own memory and stakes
- avoid inventing emotion
- do not conceal AI use where rules require disclosure

### Social Posts And Casual Notes

Watch for:

- polished hook plus three bullets
- `just wanted to share`
- `friendly reminder`
- `here's the thing`
- fake hot-take cadence
- excessive emojis or title-case hooks

Better moves:

- use one concrete moment
- write like one person to another
- let the post end without a grand lesson

### Technical Writing

Watch for:

- `seamlessly integrates`
- `robust and scalable architecture`
- `developer-friendly experience`
- `designed to simplify`
- removing necessary repetition of exact terms

Better moves:

- keep exact API names, commands, configs, and file paths
- prefer plain sequence
- keep boring precision over stylish variation

## Legitimate Uses And False Positives

Some words that look like AI tells are normal in specific domains. Do not remove them automatically.

- `robust`: normal in engineering, statistics, and reliability contexts when it describes fault tolerance or sensitivity.
- `ecosystem`: normal in platform strategy, biology, venture, and developer-tool writing when it names interacting participants.
- `leverage`: normal in finance and mechanics; often inflated in business prose.
- `actionable`: normal in analytics, dashboards, and research translation when it means someone can act on the output.
- `nuanced`: normal when the paragraph actually distinguishes cases, tradeoffs, or exceptions.
- Formal transitions such as `therefore`, `however`, and `furthermore`: normal in academic, legal, and technical prose when they preserve logical flow.
- Non-native English grammar, formal phrasing, and simple sentence structure are not proof of AI authorship.

If a term is precise for the field, keep it. If it is only decoration, replace it with the concrete claim.

## Deep Rewrite Checklist

Before returning a deep humanizer rewrite, ask:

1. Did I remove chatbot artifacts?
2. Did I cut grand framing that does not add evidence?
3. Did I replace importance claims with mechanisms?
4. Did I preserve every material claim, hedge, number, citation, quote, and domain term?
5. Did I avoid adding fake examples, stories, slang, or emotion?
6. Did I keep legitimate formal or technical terms when the genre needs them?
7. Did I avoid a new formula: punchy, aphoristic, overly casual, or mechanically varied?
8. Does the final text sound like the author's intent, not like an editor showing off?

## Rewrite Workflow

1. Audit the draft using the core scan and anti-pattern catalog. Look for phrase clusters, sentence moves, and structural habits rather than isolated words.
2. Mark protected spans mentally and leave them unchanged.
3. Build a semantic inventory from the first pass and keep it visible while editing.
4. Rewrite the unprotected prose.
5. Where the source is vague, make the sentence more concrete only using information already present. If a useful example is missing, either stay general or flag that the user could add one.
6. Read the rewrite against the semantic inventory and original text. Check for changed speech act, omitted material ideas, strengthened claims, weakened hedges, altered audience, or changed source support.
7. Run a second short audit for remaining AI tells, especially inflated significance, vague attribution, uniform rhythm, generic transitions, assistant artifacts, replacement stock styles, and conversational markers that feel pasted on instead of earned.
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

If the user asks for paste-ready prose, a short conversational edit, or "just rewrite it," return only the rewrite unless a real risk needs to be flagged. Avoid adding headings when the headings would make the response feel more AI-generated than the prose.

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
- For conversational text, small useful messiness, mundane specifics, and real self-correction were preserved when they carried meaning.
- For case or business memo text, the decision-maker, numbers, dates, tradeoff, exhibit references, and recommendation strength still match the source.
- No user-facing output exposes private materials, local files, or private provenance.
