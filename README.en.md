# order-keeper （秩序者）

[中文](README.md) | [English](README.en.md)

order-keeper is a skill built specifically for Muse, and it does one thing: restore order. After a major rule change, the old wording stays in memory and rule files, fighting the new rules, and my Muse gets dumber the more I use it. Say 「秩序者」 and it audits everything, lists findings without changing anything, and only deletes item by item after I approve. Once the conflicting old wording is gone, Muse works by one set of rules again, and order is restored.

## What it solves

You change a rule, drop a project, or rename something — but the old wording still lives on in long-term memory, persona files, rule files, skill indexes, scheduled jobs, notes, space copy and external copies, still teaching your assistant to work by the old rules. Conflicts don't disappear on their own; they blow up at the start of the next task.

Say 「秩序者」 and it audits all of those places, finds the sentences that contradict each other, and **lists them without changing anything**. You decide what stays, what goes, and what counts as an exception; after approval it cleans up item by item, checks for residue, runs independent verification, and closes each item. It also checks four memory-health items: refusal-sample residue, persona ratio, compaction pollution, and the 40k-character line.

Field record: one full-file conflict audit found 11 items to fix; one workspace-wide stale-rule audit found 53 conflict groups (about 18 heavy, 20 medium, 15 minor), all fixed with independent verification PASS.

## Install

```bash
npx skills add JeganZhao/order-keeper --skill order-keeper
```

Or copy the `skills/order-keeper/` directory into your skills folder manually and restart your assistant.

## Directory prerequisites

The skill assumes your assistant's workspace looks roughly like this, and scans it block by block:

- Long-term memory: `MEMORY.md`, `memory/`
- Persona and rules: `SOUL.md`, `IDENTITY.md`, `AGENTS.md` (or equivalents)
- Skills and roles: `custom-skills/`, `roles/`
- Goals and scenes: `goals/`, `memory/scenes/`
- Scheduled jobs, notes, space copy, external copies: wherever yours actually live

Different directory names are fine: on first run, have your assistant map the blocks above to your actual directories. If a block doesn't exist for you (no role files, no spaces), mark it "skip" with a reason at the top of the list; the rest still works. An assistant with no long-term memory files is not a fit for this skill — long-term memory and rules are exactly what it audits.

## Usage

After a major rule change, a dropped project, or a renamed concept, say 「秩序者」 (order-keeper) in chat and it starts the full audit.

It never starts on its own — a full audit is heavy work. Running it once after a big change beats running it every day.

## License

MIT
