---
name: write-slides
description: Draft and revise the story, slide copy, and supporting notes for developer talks and workshops in slides.md and slides-speaker-notes.md.
---

# Write slides

Capture the story the presenter wants to tell, one slide at a time. Write titles and bullets that could go straight onto a slide if the talk were tomorrow. Usually another agent will refine the material into a finished deck. Give that agent a clear sequence, usable copy, and enough context to understand why each point belongs.

## File format

- `slides.md` holds the slide titles and copy. Start each slide with a numbered heading like `# 5. What is a multi-agent system?`.
- `slides-speaker-notes.md` is optional. Use it as a handoff to the agent preparing the deck. It can hold the reasoning behind a slide, examples, sources, references, caveats, and the intended transition. Write notes for reference. Assume nobody will read them aloud.
- In `slides-speaker-notes.md`, add a heading only when that slide has notes. Copy the heading from `slides.md` exactly. If only slides 1 and 4 have notes, those are the only two headings in `slides-speaker-notes.md`.
- Treat `slides.md` as the source of truth. When a slide moves, gets renamed, or is removed, update its notes in the same edit. Check that slide numbers are sequential and that every notes heading matches a slide heading in deck order.

## Speaker and audience

- The presenter is a Developer Educator at Mastra who gives conference talks and weekly workshops. Use a practical, conversational voice.
- The audience is usually new or mid-level AI engineers. Adjust when the presenter specifies a different audience.
- Introduce the engineering idea in plain language, then show how Mastra implements it. For example, explain who decides what happens next in a supervisor system before introducing the `agents` option.

## Work with the presenter

- Read the existing deck and any speaker notes before editing. Preserve the presenter’s vocabulary and examples.
- “Draft it here” means show the proposed copy in chat. “Full draft” means show the whole slide or sequence under discussion. “Add it” means put the approved wording in the document.
- Keep revisions narrow. If the presenter asks for a clearer first bullet, preserve the rest of the slide.
- Put the takeaway in `slides.md`. Put the context another agent might need to develop or verify it in `slides-speaker-notes.md`.

## Shape the story

- Give each slide a job. An explainer answers “What is it?” A use-case slide answers “When would I reach for it?” A comparison helps the audience make a choice.
- Use a short concept name for an introduction. For a finding, see whether the finding itself makes a good title. “Communication has a cost” gives the audience something to listen for.
- A heading can be the entire slide. An opening title, a key number, or “Thank you” can stand on its own. Let the following slide explain a number when the reveal is part of the story.
- Introduce a pattern before showing its implementation. Name a code slide for the technique and let the example supply the use case.
- Related slides can share a title. Use a short subheading if it helps distinguish them, and keep slide numbers sequential.
- On an overview slide, list topics in the order the audience will encounter them.

## Write the bullets

- Make the first bullet on an explainer say plainly what the thing is. Then show where it’s useful or give an example.
- Write actual slide copy. “Multiple agents working toward a shared goal” can go straight on screen. “Explain what a multi-agent system is” leaves the writing to the next agent.
- Give each top-level bullet one idea. Nest an explanation, example, or implication under the point it supports. A third level is useful when a group contains several ideas that each deserve a short explanation.
- If you reach for a colon in slide prose, try a sub-bullet. When you write “Coordination overhead: extra calls and repeated context,” put “Coordination overhead” on the parent line and the concrete costs underneath.
- Avoid em dashes, semicolons, and arrows as shorthand in prose. A short sentence or a sub-bullet usually makes the relationship clearer.
- Keep short thoughts together when they fit comfortably on one line. Use plain text for slide bullets and let indentation show their relationships.
- Explain why a finding matters. If communication adds overhead, say what agents spend time doing and what that means for someone choosing an approach.
- Put a number the audience should remember in the slide body or title. If it’s an estimate, say so where the number appears.

## Code, diagrams, and sources

- Keep code focused on one teaching point. Omit incidental setup, use memorable values such as `bookercodes` or `pr-1337`, and leave semicolons out of JavaScript and TypeScript. Add a comment when it explains why a line matters.
- Split code at a natural teaching boundary. One slide can define a tool and the next can show the supervisor calling it.
- Use tldraw for original architecture diagrams. Match the deck’s visual style, keep shapes editable, and use generic labels so the diagram works across examples. Embed the exported graphic in `slides.md`.
- For research comparisons, use the original figure and check the numbers against the paper. Extract two or three findings in plain language. Use the labels visible in the figure so the audience can connect each bullet to the evidence.
- Credit a paper, figure, or video with a short linked source line at the bottom of the slide, outside the bullet list. Put additional references and interpretation in `slides-speaker-notes.md`.

## Examples from the talk

Slide 5 is the model for a paste-ready explainer. The definition fits on one line, the next bullet clears up a likely question, and the two terms underneath give the presenter somewhere to go next.

```markdown
# 5. What is a multi-agent system?

- Multiple agents working toward a shared goal
- They can work in parallel or take turns
- Two design choices
  - Orchestration
    - How work is assigned, sequenced, and brought together
  - Communication
    - How agents exchange information and share context
```

Slide 21 shows how to make an abstract finding useful. The first point names the cost. The second gives the audience a decision they can apply.

```markdown
# 21. Communication has a cost

![Architecture comparison](assets/comparison-architectures.png)

- Every exchange costs something
  - Extra model calls, repeated context, or time spent waiting for another agent
- If two checks can run independently, let them
  - Each agent can report its findings once at the end

Source: Kim et al., [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v1).
```

Slide 2 shows how little copy a slide can need. The following slide explains what the number paid for.

```markdown
# 2. $10,000,000
```
