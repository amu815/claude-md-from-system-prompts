# claude-md-from-system-prompts

A starter [`CLAUDE.md`](./CLAUDE.md) of **model- and product-agnostic working principles**, distilled
from Anthropic's *published* system prompts (Claude Fable 5, Claude Opus 4.8) and the official
prompt-engineering guide.

The goal: get more of a top model's good behavior in your own coding agent (Claude Code, an API
app, etc.) — without the mistake of pasting a published system prompt verbatim.

## Why not just copy the published system prompt?

Anthropic publishes the system prompts used in the claude.ai apps. It's tempting to paste one into
your own `CLAUDE.md` to "get the smart model's behavior". Copying verbatim backfires:

- **It's a per-model, per-product delta.** Each prompt is calibrated to counteract *that* model's
  tendencies inside the chat apps. Applied to a different model in a coding agent, it's miscalibrated.
- **Model-identity claims.** "This is Claude Fable 5…" will make a different model misidentify itself.
- **Product plumbing.** Artifacts, browser-storage rules, connector flows, sandbox file paths — none
  of it exists in your API/CLI agent, but it's all in the published prompt.
- **Safety boilerplate** is already trained into the model; restating it just burns context.

The useful move is to extract *principles*, not text.

## The method (reproducible)

1. Read **your own model's** published prompt as the baseline (not a different model's).
2. Drop model-identity claims, product plumbing, and trained-in safety guidance.
3. Diff against **your agent's built-in system prompt** and drop anything already active there
   (e.g. Claude Code already enforces conciseness, "follow existing conventions",
   "verify before done", "don't commit unless asked").
4. Keep only the model/product-agnostic behavioral principles — ideally **with their rationale**, so
   the model generalizes them to cases you didn't list.

`CLAUDE.md` in this repo is the result of running that method.

## Usage

Copy [`CLAUDE.md`](./CLAUDE.md) to your repo root, or to `~/.claude/CLAUDE.md` for a global default
in Claude Code. Then trim and adapt it to your stack — these are defaults, not commandments.

## Sources

- Anthropic published system prompts — https://platform.claude.com/docs/en/release-notes/system-prompts
- Anthropic prompt-engineering docs — https://docs.claude.com/en/docs/build-with-claude/prompt-engineering
- Community archive of system-prompt dumps — https://github.com/elder-plinius/CL4R1T4S

## License

[MIT](./LICENSE) — use it however you like.
