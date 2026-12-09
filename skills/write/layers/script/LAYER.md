# Video script layer

For scripts written to be spoken over video: YouTube explainers, Shorts and reels, narrated walkthroughs, voiceover for motion graphics. The reader is the person recording it. The audience hears each sentence once, at the speaker's pace, and can't scroll back. Voice mode: whoever is speaking; a brand's videos use its voice mode. The rules below hold in any mode.

## Know the job first

- **One-sentence job.** What should the viewer understand or do when the video ends? If you can't say it in one sentence, ask.
- **One idea per video.** A second idea is a second video.
- **Target length before drafting.** Get it from the brief or ask. It sets the word budget (see Timing).

## Write for the ear

- **One breath per sentence.** Aim for about 15 words, and keep almost every sentence under 25. Put the subject and verb early; a clause that comes before the subject makes the listener hold it in memory.
- **Follow the speaker's real rhythm.** Contractions and the occasional fragment are how people talk. In Class B, the speaker's own phrasing wins over these targets.
- **Repeat the noun.** Across beats, say "the interest" again where print would say "it." The listener can't look back to find what a pronoun points to.
- **Plain signposts are fine.** "Second," or "Now the fee" helps a listener who can't see the structure. The staged run-ups in `core/anti-slop.md` A6 are still banned.
- **Nothing that only works on a page.** No parentheses, slashes, "e.g.," "i.e.," "etc.," "vs.," "the former," "the latter," "see above" or "as shown below." No dashes of any kind in narration; use a period. Lists longer than three items go on screen, and the narration names the group.
- **Say the abbreviation the way the speaker says it.** Write "A-P-R" or "APR" as it will be read, and define it the first time.
- **Watch for words that trip.** Runs of s and sh sounds, stacked consonants ("sixths," "statistics"), and three or more stressed syllables in a row. Keep a list of words the speaker stumbles on in the project's `VOICE.md` and check the script against it.

## Numbers, said aloud

- **Write numbers the way the speaker will say them.** Spell out anything with a symbol, decimal, range or unit: "$1.2M" becomes "one point two million dollars," "3-5%" becomes "three to five percent." Plain counts and years can stay as digits ("30 days," "2026").
- **Round in the narration, give the exact figure on screen.** "About four thousand dollars" in the voice, "$4,120" on the card.
- **One number per sentence.** Two numbers in one breath are hard to follow; give each its own sentence or put the comparison on screen.
- **Say when a figure dates.** Rates, limits, prices and rules that change get their "as of" date said aloud or shown on screen.

## Two tracks: narration and on-screen text

- **Narration** is what the speaker says. **On-screen text** is what the viewer reads. Each track carries its own words, and no sentence appears in both.
- **On-screen text adds what the ear can't hold**: the exact number, a term spelled out, a list, a formula, a source credit. A few words per card, short enough to read inside the beat's time.
- **Captions are a separate job.** They come from the recorded transcript later in the pipeline. This script never writes them, and on-screen text is never a transcript of the narration.
- **Mark every on-screen line** in its own block under the beat (see Script file format), so the storyboard can pick it up without reading the narration.

## Beats

- **Split the script into numbered beats**, one idea or one visual change each. The storyboard maps each beat to one or more shots.
- **Every beat gets a target duration**, usually 5 to 20 seconds. A beat over 30 seconds is two beats.
- **Pauses are directions.** A deliberate silence goes on its own line in square brackets (`[pause 2s]`) and counts toward the beat's time. Lines in square brackets are never spoken.
- **Beats carry their fact IDs** on a `Facts:` line, so a claim can be traced to the fact table without markers inside the narration.

## Timing

- **Estimate spoken length from word count.** Default rate: 150 words a minute. Once the speaker has recorded once, time a real take, write their rate in the project's `VOICE.md` and use it instead.
- **Beat duration = narration words ÷ rate + pauses**, rounded to the nearest second. The script's estimate is the sum of its beats.
- **Target length** comes from the brief. If the estimate runs more than 10% over, cut.
- **Cut, don't speed up.** Never meet the target by asking for a faster read or tighter silences. Cut a beat, a weaker example or a sentence that repeats the one before.

## Hooks and openings

- **The first beat states the problem or the promise, in under 15 seconds.** Open on the concrete thing: the number, the mistake, the question the viewer typed into search.
- **Pay off the title.** The video answers whatever the title and thumbnail promise, and the first beat says when the answer comes.
- **Banned openers:** "In this video," "Before we start, hit subscribe," "You won't believe," "Stop doing X," "What most people get wrong," a countdown, invented stakes, and a cold open that teases a payoff the video doesn't deliver.
- **Run the hook through the three-question gate** in `core/facts.md`: the viewer can picture it, it can be proven, and nobody else could say it unchanged.
- **End on the last concrete point or the next action.** No recap beat, no "and that's why," and one spoken call to action at most.

## Fact table

Every claim, number, date and name in the script goes in a table at the end of the file, with its source, before anything is recorded. Finance, health and legal content does not record until every row is checked.

- **One row per fact**, with an ID (`F1`, `F2`), the claim as the narration says it, the source (name, title, link, date read) and the date it was checked.
- **A row without a source blocks recording.** It carries `[NEED: source]` until someone finds and reads one.
- **Check the rounded and the exact figure.** The narration's "about four thousand" and the card's "$4,120" both trace to the same row.
- **Re-check before each recording session** for anything dated: rates, limits, prices, rules.

## Script file format

One markdown file per video, usually `script.md`. The next stage parses it, so keep the shape exact:

- A title line `# <working title>`, then a metadata list: voice mode, target length, estimated length with word count and rate, and any open `[NEED: ...]` flags.
- One `## Beat N: <name> (<m:ss>)` heading per beat, numbered from 1, with the beat's target duration.
- Under each beat, a `### Narration` block (spoken lines and `[pause]` directions only) and an `### On screen` block (one line per card, or `none`), then a `Facts:` line (IDs, or `none`).
- A final `## Fact table` with the columns ID, Claim, Source, Checked.

A short example on a neutral topic:

```markdown
# Why February gets a 29th day

- Voice mode: Neutral
- Target length: 0:30
- Estimated length: 0:31 (75 words at 150 wpm, plus a 2s pause)
- Open flags: F1 needs a source

## Beat 1: Hook (0:06)

### Narration
Every four years, February gets an extra day. That's the calendar catching up with the sun.

### On screen
February 29

Facts: F1

## Beat 2: The gap (0:15)

### Narration
A year on the calendar is three hundred sixty-five days. The Earth takes almost a quarter of a day longer to go around the sun.
[pause 2s]
Skip the extra day and the seasons drift.

### On screen
365.2422 days

Facts: F1

## Beat 3: The fix (0:10)

### Narration
So in fifteen eighty-two, the calendar most of the world uses added a rule. Century years skip the leap day, unless they divide by four hundred.

### On screen
1900: no leap day
2000: leap day

Facts: F2

## Fact table

| ID | Claim | Source | Checked |
|---|---|---|---|
| F1 | A solar year is almost a quarter day longer than 365 days, so a day is added about every four years | [NEED: source] | |
| F2 | The Gregorian calendar's century rule dates from 1582 | Inter gravissimas, papal bull of 24 February 1582 | YYYY-MM-DD |
```

## Before recording

1. Read the whole script aloud once, at recording pace, with a timer.
2. Fix every stumble in the text. A line that tripped once usually trips again on the real take.
3. Check the timed read against the target. Over by more than 10%: cut, then read again.
4. Confirm every fact table row has a source and a checked date.
5. Read the on-screen blocks alone. Each one makes sense without the narration and repeats none of it.

## Output

The script file in the format above, with the estimated length and any `[NEED: ...]` flags at the top. For edits, the full edited script plus What changed, naming any beat cut, split or merged and the time it saved.

## Layer checks

- One-sentence job stated, and the last beat serves it.
- Every beat has a number, a name and a duration; the durations add up to the estimate, and the estimate is within 10% of the target.
- No sentence appears in both narration and on screen.
- No parentheses, slashes, dashes or text-only abbreviations in narration; numbers written as they're said.
- Every claim has a fact table row with a source, or a flag that blocks recording.
- The script was read aloud once and every stumble fixed.
