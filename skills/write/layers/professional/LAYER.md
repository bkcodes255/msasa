# Professional layer

For work email, client updates, memos and reports, SOPs and handbooks, meeting notes, READMEs, PR descriptions and commit-adjacent write-ups. The reader is busy and wants the decision or the answer.

## Rules

- **Lead with the answer.** First sentence: the decision, the result, the ask, or the number. Reasoning follows, and only the reasoning that would change the reader's mind.
- **Write for the reader you have.** A reply to someone who knows the background doesn't rebuild it (anti-slop F42).
- **One email, one ask.** Say what you need, from whom, by when.
- **Specifics over adjectives.** Amounts with currency (USD 12,400), dates, names, counts.
- **Neutral voice for reference text.** SOPs, reports and READMEs stay plain; no opinions or reactions added.
- **Bullets only for parallel items.** Reasoning stays in sentences.
- **Headings make a claim** in reports ("Cash ties out to the bank statement"), not labels ("Cash").

## Repo writing (READMEs, PRs, commits)

- Say what it does and how to use it before how it was built.
- No "this was added to replace..." narration outside changelogs (anti-slop E41).
- Code, commands, paths and link targets are never edited by the slop pass.

## Output

The final text, then What changed for edits. In embedded mode (another workflow called this), the final text only, plus a two-line What changed.

## Layer checks

- The first sentence carries the point.
- Every ask has an owner and a date.
- No personal data or secrets in anything that leaves the system: memos, PRs, commit messages, logs.
