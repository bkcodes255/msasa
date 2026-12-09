# Using Msasa in chat assistants

Chat apps without a skill system can still run Msasa. Use the one-file version, [`skills/write/playbook-standalone.md`](../skills/write/playbook-standalone.md), which holds the same rules in about 1,000 words (6,700 characters).

## Three ways to load it

**1. Paste it as the first message.** Works in any chat, including ChatGPT, Gemini, Meta AI, Copilot and Claude. Paste the whole file, then send your writing task in the next message. It lasts for that conversation only.

**2. Put it in a project or custom assistant.** Where the app lets you save standing instructions for a project or a custom assistant (Claude Projects, ChatGPT Projects or custom GPTs, Gemini Gems), paste the file into the instructions field. Every chat in that project starts with it.

**3. Attach it as a file.** If the instructions field is shorter than the playbook, upload `playbook-standalone.md` as a knowledge file instead and put one line in the instructions: "Follow playbook-standalone.md for every writing task."

Field names and limits change often, so check your app's current help page if one of these doesn't match what you see.

## Add your own voice

After the playbook, add a short block about you: who you are, who you write for, and a sample of your writing. A real sample beats any description of voice, and Msasa ranks it above its own style rules.

## What you lose without skill support

The full skill loads only the layer a job needs and runs every check in the layer files. The playbook condenses those rules into one page, so long or specialised jobs (ads, video scripts) get less detail. For those, paste the matching `skills/write/layers/<layer>/LAYER.md` after the playbook.
