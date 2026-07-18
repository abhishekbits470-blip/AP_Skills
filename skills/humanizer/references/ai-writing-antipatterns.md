# AI Writing Anti-Patterns

Use this for deep humanizer passes. Treat these as editing signals, not proof of AI authorship. The most reliable tells are clusters: a phrase, a sentence move, a structure, and a tone all pointing the same way.

Do not ban every phrase here. Some are normal in the right field. Fix the behavior behind the phrase.

## How To Use This Catalog

1. Find the highest-density pattern clusters.
2. Decide whether the pattern is wrong for the genre.
3. Preserve meaning, claims, numbers, citations, quotes, code, and user voice.
4. Replace the move, not just the word.
5. Re-read for a new fake style: over-casual, over-blunt, aphoristic, or slangy.

## Master Pattern Table

| Pattern | Common snippets | Why it feels AI-ish | Better move |
| --- | --- | --- | --- |
| Grand opening | `In today's fast-paced world`, `In an era where`, `In the ever-evolving landscape` | Opens with context nobody asked for | Start with the actual subject or problem |
| Importance without evidence | `plays a crucial role`, `is vital`, `cannot be overstated` | Declares importance instead of showing consequence | Name the consequence, user, cost, or tradeoff |
| Fake depth | `multifaceted`, `nuanced`, `complexities of` | Labels complexity without explaining it | State the specific parts or tensions |
| Formal synonym inflation | `utilize`, `facilitate`, `leverage`, `ameliorate` | Upgrades simple verbs into corporate fog | Use the plain verb unless the term is technical |
| Negative parallelism | `not just X, but Y`, `not merely X; it is Y` | Sounds balanced and insightful even when empty | Keep only the real contrast |
| False range | `from X to Y`, `whether X or Y` | Implies a spectrum where there is none | Name the actual categories or delete the frame |
| Rule-of-three padding | `clarity, efficiency, and innovation` | Adds a third abstract noun for rhythm | Keep the items that change the meaning |
| Result pivot | `The result?`, `The takeaway?`, `The impact?` | Magazine-style synthetic drama | Write the result directly |
| Generic conclusion | `Ultimately`, `In conclusion`, `the future looks bright` | Wraps up without adding information | End on the last useful point |
| Assistant throat-clearing | `Certainly`, `Of course`, `Let's dive in`, `Here is` | Shows chatbot interface rather than author voice | Remove it |
| Universal encouragement | `By embracing`, `empowers individuals`, `unlock your potential` | Motivational tone without concrete action | Name the action and who does it |
| Sanitized balance | `while there are challenges`, `it is important to consider both sides` | Performs fairness without judgment | State the actual tradeoff or uncertainty |
| Bullet-default thinking | Every idea becomes bullets | Avoids paragraph logic and natural emphasis | Use bullets only when scanning helps |
| Over-explained transitions | `Moreover`, `Furthermore`, `Additionally`, every paragraph | Makes flow feel assembled | Use transitions only where the relationship is not obvious |
| Polished sameness | Same sentence length, same paragraph length | No pressure, surprise, or emphasis | Vary length based on meaning |
| Faux casual repair | `Honestly`, `I mean`, `Look`, `Kind of` added everywhere | Casual markers become costume | Use only when they express stance or correction |

## Phrase Clusters To Audit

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
- `In this article, we will`

Rewrite move: begin the content.

### Generic Benefit Stacks

Watch for stacked abstractions:

- `clarity, efficiency, and innovation`
- `trust, transparency, and accountability`
- `growth, resilience, and success`
- `speed, scalability, and security`
- `engagement, retention, and satisfaction`

Rewrite move: keep only benefits tied to a concrete mechanism.

Weak: `The process improves speed, transparency, and accountability.`

Better: `The process assigns one owner to each ticket and shows overdue work every morning.`

### Fake Conversationality

Watch for casual markers added without function:

- `Honestly,`
- `Look,`
- `I mean,`
- `To be fair,`
- `That said,`
- `Kind of`
- `Maybe`
- `Pretty much`
- `You know`
- `Right?`

These are not bad by themselves. They work when they do something:

- `I mean` can soften a correction or restart a thought.
- `honestly` can mark a real stance.
- `kind of` can preserve uncertainty.
- `look` can signal a direct turn.
- `that said` can mark a real concession.

Rewrite move: keep the marker only if it changes tone, stance, certainty, or flow. Otherwise cut it.

## Conversational Human Texture

Conversational writing is not sloppy writing. It often has:

- contractions where the genre allows them
- small admissions of uncertainty
- short context before the point
- occasional fragments
- mixed sentence lengths
- direct address only when the audience relationship supports it
- uneven paragraph shape
- one or two lived-in specifics already present in the source
- a clear stance, including "I do not know yet" when true

Avoid manufacturing:

- slang the author does not use
- fake personal stories
- fake sensory detail
- performative vulnerability
- filler words in every sentence
- random typos
- excessive lowercase styling
- profanity unless the source already supports it

## Human Business And Case-Style Writing Signals

Human business, classroom, and case-style writing often sounds natural because it is grounded, not because it is casual. Preserve:

- concrete people, organizations, dates, dollars, percentages, exhibits, and constraints
- decisions framed as tradeoffs rather than slogans
- modal verbs such as `could`, `would`, `should`, and `might`
- contrast through `but`, `although`, `while`, and `however`
- narrative facts mixed with managerial uncertainty and decision pressure
- questions that create judgment work
- precise repetition of technical and financial terms
- numbers used as evidence, constraints, or stakes
- direct tension between options, incentives, and risks

Do not convert evidence-heavy prose into inspirational summary. Do not remove modals just to sound confident.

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
- name the before/after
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
