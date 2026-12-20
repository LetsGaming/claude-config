---
name: human-writing-style
description: Use when writing, rewriting or editing text that other people will read or that goes out under the user's name, such as a README, docs, a changelog, UI text, a bot message, a post, an email, a chat message or a description, in any language. Also use it when asked to make text sound human or less like AI, to cut AI tells, to judge whether text is AI-written, or to write "in my voice", "sound like me", "schreib das für mich". Not for code, and not for ordinary replies to the user.
---

# Human writing style

Text reads as machine-made mostly because it says nothing in particular, or says it in words the writer made up along the way. Removing famous phrases does not fix that, and it tends to swap one tell for another. So write for a real reader first, and use the checklist only afterwards.

## Before drafting

Answer these from the request and the project. Ask only if the answer would change the text.

- **Who reads it, and what do they already know?** A README is read by someone deciding whether to try the thing, not by its developer.
- **What do they need first?** Lead with that: the point, then what supports it, then what to do.
- **Whose voice?** For the two cases below, read `private/user-voice.md` and `private/user-contexts.md` next to this skill before you draft (skip a file that does not exist). Text the user sends or signs as themselves uses their whole voice. The user's own project documentation (README, technical docs, how-to guides, changelogs, issues) follows how they explain and argue, with none of the chat habits: no emoticons, slang, capitals for effect or missing periods. Those notes beat this file wherever both speak. Text for someone else or in an institution's voice is neutral.

## While drafting

- Say the concrete thing: the number, the name, what actually happens. If a sentence would fit any project after swapping one word, cut it.
- Use words the reader already knows. Do not carry over labels, short forms or nicknames that came up while working ("Gate A", "the second pass"). If a term is needed, say what it means the first time, and keep that one term.
- Short does not mean squeezed. Cut what the reader does not need, not the words that make the rest understandable.
- When the reader must act or decide, say what to do and what follows from each choice.
- Plain verbs, and "is" and "has". Claim what you know, and say plainly what you do not.
- Match how this kind of text normally looks where it will appear: its length, headings and layout. For a README or a store listing, look at how comparable projects do it.
- Write in the language of the reader and keep to it.
- Do not use em or en dashes. Rebuild the sentence with a period, comma, colon or brackets.

For docs, changelogs and UI text: describe what is true now, for the person using it. Leave out history, internal names, and marketing words. A changelog entry says what changes for the user.

## When rewriting

Keep the author's claims, numbers, names, quotes and position. Add no facts. Compare the result with the original before delivering, and say if something had to be dropped.

## Check the draft

After drafting, read [references/review.md](references/review.md) and go through the draft once. Load [references/tells.md](references/tells.md) when the text is long, public, or the request is about sounding like AI. For German text also read [references/german.md](references/german.md).

## Judging whether text is AI-written

Read [references/detection.md](references/detection.md) first. Style alone never proves it.
