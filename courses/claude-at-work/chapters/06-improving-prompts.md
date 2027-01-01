---
title: Diagnosing and improving prompts
order: 6
description: 'Module 2: learn to work out why an answer missed and fix the right thing.'
---

**After this chapter you can** work out why an answer missed and fix the right thing.

## A simple loop

1. **Compare** the result with what you wanted.
2. **Name** the specific gap.
3. **Find** the likely cause.
4. **Change** that part of the request.
5. **Test** again, ideally on more than one example.

![Compare, name the gap, find the cause, change, then test again](/courses/claude-at-work/diagrams/improve-loop.svg)

## Common problems

| Problem | Likely cause | Try |
|---|---|---|
| Too generic | Little context | Add audience, goal and facts |
| Too long or short | No length given | State the length |
| Wrong format | Format unclear | Describe it or show an example |
| Wrong tone | Reader unknown | Say who will read it |
| Invented details | Facts missing | Supply the source; ask for gaps to be marked |
| Steps skipped | Task too large | Split it |

## Example

**First request:** “Write a reply to this complaint.”

**Problem:** the reply promises a refund you cannot offer.

**Improved:** “Write a short, warm reply to this complaint. We can offer a replacement but not a refund. Do not promise anything else.”

## Try it

Claude’s meeting summary is long and hides the action items. Write one follow-up request that fixes both.

## Quick notes

- Give specific feedback; “make it better” says little.
- Change one main thing when you want to learn what helped.
- If a chat has become muddled, start again with a better brief.

## Further reading

- [Prompt engineering overview](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)

## Module 2 test

1. Which is clearer: “A 100-word friendly invite for new staff to Friday’s training” or “A really good message about the training”?
2. A draft is generic. What should you try first?
3. How should you build a report from hundreds of comments?
4. The layout keeps coming out wrong. What helps most?
5. Claude may lack some facts for a summary. What should you ask it to do?

**Answers:** 1. The first. 2. Add the audience, goal and facts. 3. Group, count and rank, checking each step. 4. Show an example of the layout. 5. Clearly mark what is missing.
