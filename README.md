# Msasa

Msasa (Swahili for sandpaper) is a writing skill for Claude and other AI agents (Codex, Cursor, Gemini CLI, Copilot), with a one-file version for any chat app. It drafts new pieces, edits drafts while keeping the writer's voice, and audits text for AI-writing patterns. It never invents a fact to fill a gap. Missing proof is marked `[NEED: ...]` in place.

It is a writing harness, not a humanizer. A humanizer takes finished text and removes tells. Msasa runs the whole job: it routes each piece to a layer with rules for that kind of writing, diagnoses the draft, writes or edits, and then runs shared gates for facts, voice and AI patterns.

## What it does

**Three jobs**

- **Write:** draft something new from a brief.
- **Edit** (the default when you paste a draft): make the smallest edit that fixes it, return the full text, and end with a short "What changed" list.
- **Detect:** name each AI-writing pattern in a piece, quote the line, and give the fix in a few words. It doesn't rewrite, score, or guess who wrote it.

**Ranked rules.** When rules conflict, the higher one wins:

1. Facts. No invented claims, numbers, names, quotes, testimonials or sources.
2. The writer's voice. A real draft or writing sample beats every style rule below it, including dash and sentence-length rules.
3. The layer, the rules for this kind of writing.
4. The anti-slop catalog: 45 patterns in 7 families, each set to Ban or Cap.
5. Fluency targets, such as grade level and sentence length.

**A diagnosis before every edit.** Msasa says in one line which case it's in. **A:** a blank brief or generic text, so it builds the argument from the facts. **B:** a draft with a real voice, so it keeps the writer's words and angle and fixes structure and tells. **C:** a point edit, so it changes only what was asked.

**Seven layers**, each with its own rules, output format and checks:

| Layer | Covers |
|---|---|
| `marketing` | Landing pages, ads, proposals, sales emails, case studies, donor appeals |
| `career` | Resumes, cover letters, LinkedIn profile and outreach, recruiter messages |
| `professional` | Work email, memos, reports, SOPs, READMEs, PR descriptions |
| `longform` | Articles, essays, application essays, blog posts |
| `social` | Posts, carousels, threads, captions |
| `community` | Faith communities of any tradition, clubs and associations: announcements, newsletters, event and livestream copy, bilingual pieces |
| `script` | Scripts spoken over video, with beats, on-screen text and a fact table |

A piece that fits two layers loads both, and the stricter rule wins.

**Loads only what a job needs.** The files total about 11,000 words, but Claude reads `SKILL.md` (about 1,000 words), the core files it needs and one layer per job. The marketing frameworks and the ads guide load only for marketing work.

**Context files and overlays.** Templates in `skills/write/context/` (VOICE, AUDIENCE, OFFER, SWIPE, LEARNINGS_LEDGER) let a project give Msasa its voice and facts once, instead of in every prompt. An overlay is a file kept in your own repo with an organization's or a person's house rules: voice modes, claims they may make, extra checks. Point Claude to it and Msasa loads it right after the layer.

## Examples

Each example uses invented material and shows the input, Msasa's output and its "What changed" notes.

1. [A landing-page hero](examples/01-landing-page-hero.md): a generic hero rebuilt from the product's one real mechanism, with the missing proof flagged.
2. [An email with a real voice in it](examples/02-email-keep-the-voice.md): the ask moved to the top, the writer's own words kept.
3. [Does this read as AI?](examples/03-detect-a-linkedin-post.md): detect mode on a LinkedIn post, pattern by pattern.
4. [A resume bullet](examples/04-resume-bullet.md): an empty bullet turned into the candidate's real result, with no stretch beyond the facts.

## Install

### Claude Code plugin

```
/plugin marketplace add bkcodes255/msasa
/plugin install msasa@msasa
```

Claude uses the skill whenever you ask for writing. You can also call it by name with `/msasa:write`.

### npx skills

```
npx skills add bkcodes255/msasa --skill write -a claude-code -g
```

Leave out `-g` to install it in the current project only. Leave out `-a` to pick your agent from a list.

### Copy the folder

Copy `skills/write` into your skills folder.

macOS or Linux:

```
git clone https://github.com/bkcodes255/msasa
cp -r msasa/skills/write ~/.claude/skills/write
```

Windows (PowerShell):

```
git clone https://github.com/bkcodes255/msasa
Copy-Item -Recurse msasa\skills\write "$env:USERPROFILE\.claude\skills\write"
```

### Other coding agents

Msasa is plain Markdown with the standard `SKILL.md` frontmatter (`name`, `description`), so agents that read skill folders can load it. `npx skills` installs it for each one:

| Agent | Install | Global skills folder |
|---|---|---|
| Codex | `npx skills add bkcodes255/msasa --skill write -a codex -g` | `~/.agents/skills/` |
| Cursor | `npx skills add bkcodes255/msasa --skill write -a cursor -g` | `~/.cursor/skills/` |
| Gemini CLI | `npx skills add bkcodes255/msasa --skill write -a gemini-cli -g` | `~/.gemini/skills/` |
| GitHub Copilot | `npx skills add bkcodes255/msasa --skill write -a github-copilot -g` | `~/.copilot/skills/` |
| Windsurf | `npx skills add bkcodes255/msasa --skill write -a windsurf -g` | `~/.codeium/windsurf/skills/` |
| OpenCode | `npx skills add bkcodes255/msasa --skill write -a opencode -g` | `~/.config/opencode/skills/` |

Without `-g`, most of them install into `.agents/skills/` in the current project. To copy by hand, put `skills/write` in the agent's skills folder from the table. The [`skills` agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) covers about 75 more agents.

The repo also has an [`AGENTS.md`](AGENTS.md), so agents that read AGENTS.md (Codex, Cursor, Copilot's coding agent and others) find the skill when you work inside a clone of this repo.

### Chat assistants

ChatGPT, Gemini, Meta AI, Copilot and other chat apps have no skill system. Paste [`skills/write/playbook-standalone.md`](skills/write/playbook-standalone.md), a one-file version of the same rules, as your first message or into a project's instructions. [Using Msasa in chat assistants](docs/chat-assistants.md) covers each way to load it.

## Use it

Ask for any writing task, or name the job:

- "Write a landing-page hero for..." (write)
- "Edit this cover letter" or "run a slop pass on this" (edit)
- "Does this read as AI?" (detect)

## Add a layer

Create `skills/write/layers/<name>/LAYER.md` with what it covers, its rules, its output format and its layer checks. Then add a row to the routing table in `skills/write/SKILL.md`.

## Sources

The rules are rewritten in Msasa's own words from:

- [bkcodes255/no-ai-slop](https://github.com/bkcodes255/no-ai-slop), a fork of petergyang/no-ai-slop (MIT): voice preservation, the edit and detect jobs, the eval checklist
- [blader/humanizer](https://github.com/blader/humanizer) v3.1.0 (MIT): the 26-pattern catalog, strength ordering, the fact audit, when not to act
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) `copywriting` v2.3.1 (MIT): Ban and Cap levels, second-generation tells, Build a Writer, declines with unlocks; the diagnosis and the three-question gate come originally from Profound's `improved-copywriting` skill (MIT)
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- Harry Dry (Marketing Examples), Julian Shapiro and Copyhackers: copy rules, the landing-page hero, frameworks
- Green & Brock (2000), Alter & Oppenheimer (2009), Loewenstein (1994), Berger & Milkman (2012): see `skills/write/layers/marketing/frameworks.md` for the scope of each finding

## Credit

Created by Brian Kileo ([@bkcodes255](https://github.com/bkcodes255)). If Msasa saved you time, you can [buy me a coffee](https://buymeacoffee.com/bkcodes255).

## License

MIT. See [LICENSE](LICENSE).
