# Tehcnical Documentation Writing

Source: [Diátaxis](https://diataxis.fr/) — a framework for technical documentation covering **content** (what to write), **style** (how to write it), and **architecture** (how to organize it).

## When to apply this document

Apply these rules to **any** task that creates, edits, restructures, or reviews documentation — including READMEs, docstrings that grow into guides, docs sites, wikis, onboarding material, and in-app help.

### Trigger words

If a prompt contains any of these words or close variants, read this file and follow it.

**Documentation terms**
docs, documentation, document (verb, when writing prose for readers), write-up, README, CONTRIBUTING, guide, user guide, developer guide, handbook, manual, wiki, knowledge base, KB, help center, help page, docs site, Docusaurus, MkDocs, Sphinx, Read the Docs, GitBook, Mintlify, Nextra, VitePress, Hugo docs, Diátaxis, Diataxis, information architecture, docs structure, table of contents, sidebar, navigation (of docs)

**Diátaxis type terms**
tutorial, getting started, quickstart, quick start, first steps, lesson, walkthrough, onboarding, learn, beginner, intro to; how-to, how to, recipe, cookbook, playbook, runbook, guide to, steps to, troubleshooting, migration guide, upgrade guide, FAQ; reference, API reference, API docs, CLI reference, command reference, configuration reference, config options, options, flags, parameters, schema, spec, glossary, changelog, error codes, docstrings, JSDoc, TSDoc, OpenAPI, man page; explanation, concepts, conceptual, overview, architecture overview, background, discussion, design rationale, why, deep dive, about, topics, ADR context

**Docs maintenance terms**
improve docs, rewrite docs, reorganize docs, restructure docs, docs review, docs audit, docs debt, update the docs, clean up docs, split this page, docs are confusing

## The four documentation types

Every piece of documentation serves exactly one of four user needs. Decide which before writing.

| Type | Orientation | Serves the user's… | Reader asks | Analogy |
|---|---|---|---|---|
| **Tutorial** | Learning | Study, through doing | "Teach me by having me do it." | A cooking lesson with a child |
| **How-to guide** | Goal / task | Work, through doing | "How do I accomplish X?" | A recipe |
| **Reference** | Information | Work, through knowing | "What exactly is X?" | A map; food packaging labels |
| **Explanation** | Understanding | Study, through knowing | "Tell me about X — why?" | A book on the science and history of cooking |

### The compass — classify any content

Ask two questions:

1. **Action or cognition?** Does the content inform *doing* or *thinking*?
2. **Acquisition or application?** Is the user *studying* or *working*?

| Content informs | User is | Type |
|---|---|---|
| Action | Acquiring (study) | **Tutorial** |
| Action | Applying (work) | **How-to guide** |
| Cognition | Applying (work) | **Reference** |
| Cognition | Acquiring (study) | **Explanation** |

Apply the compass to a whole page, a section, a paragraph, or a single sentence. Use it whenever you're unsure where content belongs.

## Core rule: never mix types

Each document (or clearly bounded section) serves one type. When content of another type is needed, **link to it** instead of including it.

- Tutorial needs a concept? → Link to explanation.
- How-to needs a full option list? → Link to reference.
- Reference starts giving steps? → Move steps to a how-to.
- Explanation starts giving instructions? → Move them to a how-to.

Tutorials and how-to guides are the most commonly confused. A tutorial teaches a beginner; a how-to serves a competent user with a goal.

---

## Tutorials

**Purpose:** A lesson. The learner gains skills and confidence by completing a meaningful, achievable project under guidance. The goal is learning, not getting work done.

**Do**
- State up front what the learner will build or achieve.
- Give concrete, unambiguous steps in a fixed order.
- Produce a visible result at every step, early and often.
- Show expected output so the learner knows they're on track. Flag likely mistakes.
- Point out what to notice (e.g., a changed prompt, a new file).
- Make steps repeatable.
- Keep it usefully complete: cover every action, tool, and concept the learner needs for this project.
- Briefly acknowledge what the learner accomplished at the end.
- Test it end to end. It must work for every reader, every time.

**Don't**
- Explain. Keep explanation minimal; link out for depth.
- Offer options, alternatives, or choices.
- Generalize or abstract.
- Dump information.
- Open with "In this tutorial you will learn…" (presumptuous).

**Language patterns**
- "In this tutorial, we will…"
- "First, do X. Now, do Y. Now that you have done Y, do Z."
- "The output should look something like…"
- "Notice that…" / "Let's check…"
- "We do X before Y because… (see [explanation link])."

---

## How-to guides

**Purpose:** Directions that help an already-competent user accomplish a specific real-world goal or solve a specific problem.

**Do**
- Define the guide by the user's goal, not by a tool or feature. A goal may span several tools.
- State the problem or task clearly at the start.
- Assume competence. Include only the actions and judgment needed.
- Order steps logically, minimizing context switches.
- Use conditionals for real-world variation ("If you need X, do Y").
- Allow forks, multiple entry/exit points, and reader judgment where needed.
- Start and end at meaningful points; favor usefulness over completeness.
- Link to reference for full details.
- Title as **"How to [do specific thing]"**.

**Don't**
- Teach or explain; no history or background.
- Include trivial steps a competent user already knows.
- Describe UI/machinery operations instead of user goals.
- Force every task into a rigid linear procedure.
- Try to cover every possible case in one guide.
- Pick topics too broad to be actionable ("How to build a web app").

**Titles**
- ✅ "How to configure retry back-off"
- ⚠️ "Configuring retry back-off" (ambiguous — could be about whether to)
- ❌ "Retry back-off" (could be how, what, or why)

**Language patterns**
- "This guide shows you how to…"
- "If you want X, do Y. To achieve W, do Z."
- "See the [X reference] for all options."

---

## Reference

**Purpose:** Accurate, complete technical description of the product — consulted, not read. Structured by the product, not by user journeys.

**Do**
- Describe, and only describe. Neutral, austere, factual tone.
- Prioritize accuracy, precision, completeness, clarity.
- Use consistent, standard structure and formatting across all entries.
- Mirror the product's own structure (modules, commands, endpoints, config sections).
- List commands, options, flags, parameters, return values, defaults, types, limits, error messages.
- Include brief usage examples that illustrate without instructing.
- State rules and warnings directly ("You must…", "Never…").
- Auto-generate from code where possible (API docs, CLI help, schemas) — then review and supplement.

**Don't**
- Explain why, instruct step by step, or give opinions.
- Include marketing language, speculation, or hedging.
- Be creative or stylistically varied.
- Mix in recipes or tutorials.

**Language patterns**
- "`--timeout <seconds>`: Maximum wait time. Default: `30`."
- "Returns `null` if the key does not exist."
- "You must not call X before Y is initialized."

---

## Explanation

**Purpose:** Discursive, understanding-oriented discussion of a topic. Answers "why?" and "tell me about…". Readable away from the product.

**Do**
- Take a high-level, wide view of a topic or area of knowledge.
- Provide context: design decisions, history, constraints, trade-offs.
- Make connections to related topics, even outside the product.
- Discuss alternatives, counter-examples, and multiple approaches.
- Offer reasoned opinions and acknowledge other viewpoints.
- Use a real or imagined "why" question to bound scope.
- Title as "About [topic]" or similar; section may be named Concepts, Background, Topics, or Discussion.

**Don't**
- Slip in instructions (→ how-to) or technical specs (→ reference).
- Just list facts or give directions.
- Let scope grow without bounds.
- Treat it as optional. Without it, users' knowledge stays fragmented.

**Language patterns**
- "The reason for X is that, historically, Y…"
- "W is generally better than Z, because…"
- "An X in this system is similar to a W in system Z. However…"
- "Some teams prefer W because Z. This works, but…"
- "X interacts with Y as follows…"

---

## Agent workflow

Don't plan a grand restructure. Improve incrementally.

1. **Choose something.** The page or section you were asked about, or the one you're editing — small is fine (a paragraph, a sentence).
2. **Assess it with the compass.** Which user need does it serve? How well? Is the language right for its type? Does it contain content of another type?
3. **Decide one action.** The single change that most improves it now: add, move, remove, split, rename, or link.
4. **Do it and finish it.** Make the change complete and shippable.
5. **Repeat.**

**Structure rules**
- Do not create empty Tutorials / How-to / Reference / Explanation sections up front. Structure should emerge as content is classified and improved.
- When reorganizing, move content to the type it belongs to and leave a link in its place.
- Documentation is never finished, but each state should be complete: useful and appropriate for where the project is.

**When writing new docs**
1. Identify the reader and their need with the compass.
2. Pick exactly one type.
3. Follow that type's Do/Don't list and language patterns.
4. Link to other types instead of embedding them.
5. For tutorials and how-tos, verify every command and code sample actually runs.

## Review checklist
- [ ] Each page/section serves exactly one Diátaxis type
- [ ] No explanation creeping into tutorials or how-tos
- [ ] No instructions in reference or explanation
- [ ] Tutorial: concrete, ordered, visible results, expected output shown, tested end to end
- [ ] How-to: goal-focused title starting "How to…", assumes competence, handles variation
- [ ] Reference: complete, consistent format, mirrors product structure, neutral tone
- [ ] Explanation: provides context and "why", bounded scope, discusses alternatives
- [ ] Cross-links connect the four types where readers need to switch modes
- [ ] Code samples and commands are verified
