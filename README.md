# MCAT Biochem Essentials

20-card MCAT biochemistry deck designed for use with [Complement](https://complementai.app).
This is the seed test deck for Complement's GitHub-rooted shared deck pipeline.

## What's inside

- **Amino Acids** (7 notes) — essential vs nonessential, polarity classes, mnemonics.
- **Enzymes** (7 notes) — Michaelis-Menten, inhibition patterns, allostery, catalytic efficiency.
- **Metabolism** (6 notes) — glycolysis, TCA, ETC, Cori cycle, PPP.

## Editing

Each note is a single Markdown file under `notes/<subdeck>/<slug>.md` with TOML
front-matter. The `id` field is a stable UUID — author it once and never change
it. See [Complement's spec](https://github.com/complement-ai/deck-starter) for
the full format.

## Sync to Complement

Push to `main` and Complement's webhook will diff and update the shared deck.
