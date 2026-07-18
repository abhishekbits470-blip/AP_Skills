# AI Writing Patterns

Use this as a checklist, not a verdict. A single pattern rarely proves anything. Look for clusters, density, and whether the pattern is wrong for the genre.

## Scan Order

1. Structure and shape.
2. Significance inflation and promotional language.
3. Vocabulary and filler.
4. Grammar-level patterns.
5. Rhythm and style.
6. Source, citation, and chatbot artifacts.
7. Human texture worth preserving.

For a deeper pass, read `ai-writing-antipatterns.md` after this file. Use it for snippet-level examples, phrase clusters, and rewrite moves.

## Structure Patterns

- Formulaic section shapes: every section has the same setup, list, and takeaway.
- Repeated "why it matters," "key takeaway," or "bottom line" blocks.
- Lists that all have the same length or identical grammar.
- Bullet lists doing the job of prose.
- Generic "challenges and future prospects" endings.

Fix by varying structure only where the structure feels generated. Keep real lists when lists are the clearest form.

## Significance Inflation

Watch for:

- stands as, serves as, testament to, reminder of
- pivotal, vital, crucial, groundbreaking, transformative
- underscores its importance
- marks a shift
- broader landscape
- indelible mark
- deeply rooted legacy

Fix by stating what happened and why it matters in concrete terms. If the sentence still works after deleting the grand claim, delete it.

## Promotional Language

Watch for:

- nestled, vibrant, breathtaking, must-visit, stunning
- rich cultural heritage
- world-class, best-in-class, cutting-edge
- seamless, robust, thriving
- boasts, showcases, exemplifies

Fix by replacing praise with facts, examples, numbers, constraints, or plain description.

## Superficial Analysis

Watch for present-participle endings that add fake depth:

- highlighting
- underscoring
- emphasizing
- reflecting
- symbolizing
- fostering
- showcasing
- contributing to

Fix by cutting the phrase or turning it into a sourced, specific sentence.

## Vague Attribution

Watch for:

- experts believe
- research suggests
- observers note
- industry leaders agree
- several sources say
- widely regarded

Fix by naming the source, paper, report, person, or evidence. If no source exists, remove the attribution or flag it.

## AI Vocabulary Clusters

Flag clusters, not every isolated word.

High-priority words and phrases:

- delve, dive into, unpack
- landscape, realm, tapestry, ecosystem when metaphorical
- leverage as a verb, utilize
- intricate, meticulous, nuanced, multifaceted
- foster, bolster, facilitate, streamline, empower
- seamless, robust, comprehensive, actionable
- pivotal, crucial, significant when unspecific
- moreover, furthermore, additionally
- in today's, in an era where, when it comes to
- at its core, the real question is, what really matters

Fix by using simpler words or restructuring the sentence around the actual claim.

## Grammar-Level Patterns

- Copula avoidance: "serves as," "stands as," "features," "boasts" where "is" or "has" is clearer.
- Negative parallelism: "not just X, but Y" or "not only X but also Y" used repeatedly.
- Rule-of-three padding: three abstract nouns where the third item adds no value.
- Synonym cycling: changing names for the same thing to avoid repetition.
- False ranges: "from X to Y" when X and Y are not a meaningful range.
- Passive or subjectless fragments where the actor matters.

Fix by being direct. Repeat the clearest term when needed.

## Rhythm And Style

- Uniform sentence length.
- Every paragraph around the same size.
- Too many tidy transitions.
- Over-corrected editorial style: every sentence is short, declarative, maxim-like, or built around commands such as "Say X," "Cut Y," or "Name Z."
- Repeated one-job or earn-its-place phrasing that sounds like writing advice rather than the user's own prose.
- Em dash or double-hyphen as dramatic aside.
- Boldface overuse.
- Emoji in headings or professional prose.
- Inline-header list items.
- Title case headings when the document otherwise uses plain sentence case.
- Curly quotes only when they are wrong for the medium.

Fix by matching the genre and source voice. Vary rhythm because the draft needs it, not because "human" means clipped or punchy. Do not impose casual rhythm on formal work.

## Legitimate Uses And False Positives

Some words that look like AI tells are normal in specific domains. Do not remove them automatically.

- `robust`: normal in engineering, statistics, and reliability contexts when it describes fault tolerance or sensitivity.
- `ecosystem`: normal in platform strategy, biology, venture, and developer-tool writing when it names interacting participants.
- `leverage`: normal in finance and mechanics; often inflated in business prose.
- `actionable`: normal in analytics, dashboards, and research translation when it means someone can act on the output.
- `nuanced`: normal when the paragraph actually distinguishes cases, tradeoffs, or exceptions.
- Formal transitions such as `therefore`, `however`, and `furthermore`: normal in academic, legal, and technical prose when they preserve logical flow.

If a term is precise for the field, keep it. If it is only decoration, replace it with the concrete claim.

## Chatbot And Tool Artifacts

Remove or flag:

- Of course, Certainly, Great question, I hope this helps
- Let me know if you want
- Here is an overview
- As of my last update
- Based on available information when it is just covering uncertainty
- Placeholder tokens like `[insert source]`
- AI citation artifacts such as `turn0search0`, `oaicite`, `contentReference`, or `utm_source=chatgpt.com`

## Generic Conclusions

Watch for:

- the future looks bright
- exciting times lie ahead
- only time will tell
- a step in the right direction
- poised for growth

Fix by ending on a specific implication, next step, unresolved tension, or nothing.

## Human Signals To Preserve

- Specific dates, places, measurements, names, and constraints.
- Mixed feelings and unresolved tension.
- Personal choices the author can defend.
- Slight asymmetry in structure.
- Useful fragments and asides.
- Domain-specific repetition.
- Plain formal prose when the genre calls for it.
- Natural conversational markers such as "I mean," "honestly," "kind of," "maybe," "but," and "so" when they express stance, uncertainty, repair, or flow. Do not sprinkle them in just to sound casual.
