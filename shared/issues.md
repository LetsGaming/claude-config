# Issues

Read this before you open, comment on or close an issue.

An issue is a request for work that is still open: a bug, a feature, or a decision someone has to make. Write it for a person who opens the repository in three months and has not seen the session. It is not a notebook for the agent.

## When to open one

Open one only when all three are true:

1. The work, bug or decision is still open when you stop, and neither this session nor its plan will finish it.
2. It is one topic that one change or one decision can close.
3. Nothing else holds it: no existing issue, no plan step, no note in the docs.

These are not issues. Put them where they belong:

- Work finished in the same session: the commit message.
- Why something was built this way, or an alternative that was rejected: the commit message. If it matters for longer, the project's docs or changelog.
- A change to behavior, stored data or a public interface: the changelog or migration notes.
- A limit that is accepted on purpose: the docs.
- Findings of an audit or review: they stay in the audit and its plan. Open issues only for findings still open when the plan ends, one per finding.
- Progress notes and status updates.

Before opening more than three issues at once, show me the list and ask.

## How to write one

- Load `human-writing-style` first.
- Title: the problem or the wanted result, as a user of the project would say it. Not the work it came from ("Follow-ups from", "Open points after").
- Body: what happens or is missing and how to see it, what should happen, and what is known about the cause. Add what blocks it or which decision is needed. Plain prose, usually under ten lines, no headings for a short issue.
- If the repository has an issue template, use it and delete the parts you cannot fill.
- No session state ("not pushed yet"), no plan step numbers, no names coined while working. Name files and functions, not line numbers.
- Set a label that the repository already has.
- A check only a person can do, and a follow-up due on a date, are valid issues. Put the date in the title.

## Afterwards

- Search first. Comment on an existing issue instead of opening a duplicate.
- Comment only when a reader needs something new: a fact, a decision, the fix.
- Close through the commit or pull request that fixes it ("Fixes #12"). Add a sentence only when the fix differs from what the issue says. Do not repeat the body.
- Never put secrets or personal data in an issue. A secret to rotate never becomes an issue.
- If the repository has no issue tracker, say so. Do not invent a substitute.
