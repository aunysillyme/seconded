# SECONDED

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/aunysillyme/seconded/badge)](https://scorecard.dev/viewer/?uri=github.com/aunysillyme/seconded)

**A concern is heard when a second person has it too.**

Camp AI, Season 2 Episode 9, theme "Group Red Flag Detector". Built live in the window.

Live: https://aunysillyme.github.io/seconded/ · Worker: https://seconded-room.aunysillyme.workers.dev

## How it works

1. The owner pastes a plan, one line per plan line, and gets a room code.
2. Reviewers open the link and flag lines, with an optional one-line why. Everyone must flag at least two lines before sealing, so having flagged at all identifies nobody.
3. The owner reveals. A line's flag text unseals only when two independent people flagged it. A lone flag is a count and a black bar, for everyone, owner included, forever.
4. The owner answers every seconded line (fix / accept / stop). The stamp reads NO GO until the last one is answered, then GO.
5. GO lands everyone on the final sheet: the corrected plan as a clean document, fixes in place, stopped lines out, one button to copy it. The marked-up review stays one tap away.

Four sample plans on the share sheet carry intentional mistakes, so a demo room has something to flag in the first ten seconds.

No cap on reviewers. Threshold stays two.

Known limit, on purpose: a determined person with a second browser can second themselves. The promise is against the owner and the rest of the group, not against an adversary with two devices. Owner-issued invites would make the owner the gatekeeper of who may flag, which inverts the product.

## Stack

- `index.html`: one self-contained page. Pleading paper, redaction bars, three colors.
- `worker/`: a Cloudflare Worker with one SQLite Durable Object per room (`idFromName(code)`). No database, no model at runtime. The seal rule lives in the worker, not the page: the view handed out never carries a reviewer token, and sealed text never leaves the room.
- `worker/test.mjs`: 40 assertions against the live worker.
- `AUDIT.md`: the Codex audit brief, its eight findings, and what was done with each.

Runtime cost: $0 (GitHub Pages + Workers free tier).

## Built for Camp AI

Made in a 30-minute live build window for **[Camp AI](https://campai.space)**, Season 2, Episode 9, theme "Group Red Flag Detector".

Camp AI is run by Cortex Research Group: a theme drops, everyone builds against the clock, then everyone rates everyone. It is the reason this exists, and the 30 minutes is the point.

Shout out to Mansa for running it: [@NFTmansa](https://x.com/NFTmansa) on X, [NFTcolumn](https://github.com/NFTcolumn) on GitHub. The platform itself is open source under MIT: [cortexresearch/camp-ai-platform](https://github.com/cortexresearch/camp-ai-platform).

## Common questions

### How does SECONDED protect anonymity when reviewing a plan?

No names are ever collected. Every participant flags at least two lines, a lone flag stays sealed, and a concern unseals only when a second person independently flags the same line.

### What is SECONDED best used for?

It works well for product specs, project plans, launch checklists, and team retrospectives where people hesitate to voice a red flag unless they know someone else sees it too.

### What happens after a concern is seconded?

Every unsealed concern appears on the shared board so the plan owner can address each corroborated risk directly before execution starts.

### Can I run SECONDED for free?

Yes. Use the live hosted app at [aunysillyme.github.io/seconded](https://aunysillyme.github.io/seconded/) or self-host the static HTML frontend and Cloudflare Worker on free tiers.
