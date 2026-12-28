# Order Keeper (order-keeper)

[中文](README.md) | [English](README.en.md)

Order Keeper is a skill built for Muse. It does one thing: restore order.

After a big rule change, old wording still lives in memory and rule files, fighting the new rules, and Muse gets more confused the longer you use it. Say "秩序者" (the trigger word, in Chinese) and it scans the enumerated scope, lists every old-vs-new conflict without changing a word; you only mark the exceptions you disagree with, the rest follows the suggested fixes, nothing moves until you reply, and heavy conflicts and deletions always need your explicit approval. Once the conflicting old wording is gone, Muse works by one set of rules again.

## The problem it solves

You change a rule, drop a project, or rename something, and the old wording still lives on in long-term memory, persona files, rule files, indexes, scheduled jobs, space copy and external copies, still making Muse work by the old rules. Conflicts don't disappear on their own; they blow up at the start of the next task.

## Install

Send this repo's link to your Muse and have it copy `skills/order-keeper/` into your custom skills directory (`~/workspace/custom-skills/order-keeper/`), and restart Muse.

Or copy the same directory by hand (back up any old version first) and restart Muse. Note: `npx skills add` installs into `.agents/skills/`, which is not Muse's skills directory — Muse won't see it there, so don't install that way.

The skill itself is plain documentation with no scripts; scanning external copies may access the services they live on. No directory requirements for the scan: it covers whatever files you actually have and skips the rest.

## Usage

After changing rules, dropping a project, or renaming something, just say "秩序者" in chat (the trigger is the Chinese word; "order keeper" in English does not trigger it). It never starts on its own — a full-scope scan is heavy work, best run once after a big change rather than every day.

What happens when it runs:

1. It writes down the current rules and derives the old-wording keywords for you to check;
2. It scans the enumerated scope for old-vs-new conflicts, runs four memory-health checks along the way (refusal-sample residue, persona ratio, compaction pollution, and the 40k-character line — finding the disease in the memory itself, so order is restored cleanly), scans for residue from deleted projects (hidden directories, leftover workspace directories, trash entries, retired scheduled-job definitions and archives, token files reported by location only, large caches by size only), and lists everything with evidence and suggested fixes, changing nothing;
3. You only mark exceptions; the rest is deleted or edited as suggested, nothing moves until you reply, and heavy conflicts and deletions always need explicit approval; backups are made before edits and deletions go to the trash; scheduled jobs, space copy and external copies get recommendations only, never edited live;
4. It rescans to verify, an independent checker spot-checks the work, and it closes out item by item.

## Changelog

- 2026-12-28: Added deleted-project residue scanning. When triggered, it enumerates hidden directories, leftover workspace directories, trash entries, retired scheduled-job definitions and archives, token and credential files (location only), and large caches (size only), lists them, and deletes only after explicit approval — never automatic cleanup. It exists because I deleted a project and only removed the visible pile; the residue surfaced days later.

## License

MIT
