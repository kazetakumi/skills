---
name: research-topic-to-learn
description: Builds a research plan for any topic, with a narrowed question, a source list, a note workflow, source checks, and a final output. Use when the user wants to research, study, or deeply learn a topic, asks "how do I research X", "plan my research on X", or "find sources for X".
---

# Research topic to learn

Turn a topic into a research plan the user can start today. Save it as HTML.

## Rules

- Never invent a source. Verify each title, author, and year with a search before listing it.
- Mark a source "unverified" if you cannot confirm it.
- Ask the user one question only if the topic has no clear interest or level. Otherwise name the assumption and continue.
- Write the plan in Simplified Technical English (Rule 4 in CLAUDE.md).

## Steps

1. **Choose the topic.**
   - Ask which method fits. Top-down: the user knows the title. Bottom-up: the user reads first and the question appears.
   - Narrow the topic to one testable question. Pick depth or breadth. State the choice.
   - Check for real curiosity. Never pick a topic the user "should" know.
2. **Find sources.**
   - List 2-3 shallow media items first (video, article, Wikipedia). List the key terms they teach.
   - List 3-5 deep sources (papers, books). Prefer heavily cited ones.
   - Add at least one source that disagrees with the main view.
   - Tell the user how to read each one: abstract, conclusion, relevant chapters only.
   - Tell the user to save all sources in a reference manager (for example Zotero).
3. **Set the habit.** Give a daily block (length and time), one fixed place, and a one-line journal template: "Read X. Open question: Y."
4. **Organize the notes.** Use the funnel: inspection, to read, insights, order. For each source: rewrite key points in own words, find problems and disagreements, connect concepts, update the index note.
5. **Think critically.** Run the CRAP test on the top sources. See [REFERENCE.md](REFERENCE.md).
6. **Make an output.** Name one concrete output (essay, post, video, experiment). The output gives the study a purpose.

## Output

Save to `research/<slug>.html` in the working directory. Use the HTML style in Rule 5 of CLAUDE.md. Use one section per step. Show a short summary in chat, then the path.

## Example

See [EXAMPLES.md](EXAMPLES.md) for a full plan on tokenizer token-count gaps.
