# kling anime fight prompting

moderation-safe anime fight prompting rules and an agent skill for Kling 4.5 Preview and Higgsfield.

## what it solves

Kling 4.5 Preview runs two filters on anime prompts:

- a strict IP/copyright classifier that flags recognizable anime characters, series names, and named attacks
- a sensitive safety classifier that can misread physical phrasing and long negative-prompt lists

on wrappers like Higgsfield, both usually show up as a generic "NSFW" or "Restricted content detected" error, and the credits get refunded. the prompt often looks harmless, so the cause isn't obvious.

this repo has the rules that get original, anime-style fight scenes past both filters: describe characters and moves by what they look like, not by what they're called, and keep anything a safety classifier could misread out of the prompt.

## what's inside

| file | what it is |
| --- | --- |
| [`SKILL.md`](SKILL.md) | the agent skill: condensed rules, the two-pass retry workflow, the 45s fight structure, and both V1 and V2 rulesets |
| [`prompts/v1-ip-scrubbing-rules.txt`](prompts/v1-ip-scrubbing-rules.txt) | V1: the baseline IP-scrubbing ruleset |
| [`prompts/v2-hardened-moderation-safe.txt`](prompts/v2-hardened-moderation-safe.txt) | V2: the hardened ruleset that also covers hidden safety-filter triggers |
| [`research/x-pokemon-fight-research.md`](research/x-pokemon-fight-research.md) | Dec 20, 2026 research on viral anime fight posts on X and the prompts/workflows behind them |

use V2 by default. V1 is kept as the simpler baseline.

## quickstart

**option 1: paste into a chat model**

1. copy [`prompts/v2-hardened-moderation-safe.txt`](prompts/v2-hardened-moderation-safe.txt) into ChatGPT, Claude, or Grok.
2. paste the anime fight prompt you want cleaned up below it.
3. ask for a rewritten prompt, then generate with the rewrite.

**option 2: install as an agent skill**

put `SKILL.md` in a folder named `anime-fight-no-ip-infringement` inside your agent's skills directory, for example:

- Claude Code: `.claude/skills/anime-fight-no-ip-infringement/SKILL.md`
- Codex: `.codex/skills/anime-fight-no-ip-infringement/SKILL.md`
- Cursor or other agents: your agent's skills folder, same folder name

after that, ask the agent to write or fix an anime fight prompt and it will apply the rules.

## the 5 core rules (V2)

1. **no IP, character, or series names.** give each fighter a fixed original label plus concrete visuals (hair, markings, outfit, rim light), and repeat the label instead of using pronouns.
2. **named moves become literal visuals.** describe what happens on screen, e.g. "a compressed, rapidly spinning translucent blue-white wind sphere glowing in an upturned palm" instead of the move's name.
3. **no hidden safety triggers.** rewrite wording that could read as choking, neck or throat grabs, tight collars, blood, or gore. keep negative prompts to 0 or 1 phrase, because long "no blood, no gore..." lists put flagged words into the prompt.
4. **clean reference images, short test clips.** never upload official screenshots, manga panels, logos, or turnaround sheets. use a freshly generated first frame, and for two-fighter scenes consider showing only one fighter in it. test risky ideas at 5s first.
5. **two-pass retry.** if pass 1 is rejected: soften anything that looks too close to a canon design, rewrite every effect as pure visuals, switch to a new, less obvious first frame, and retry at 5s.

## 45s fights: draft first, then finalize

- start from a clean 16:9 stylized first frame.
- lay the fight out as timed beats that keep escalating, with no resets: standoff, first exchange, power unlock, airborne and environmental destruction, finishers, then the finish.
- add an `Audio:` line and one minimal negative line: `No on-screen text.`
- draft at `480p` with draft mode on to check that the prompt passes moderation and the choreography works, then finalize the drafts you like at `1080p`.

## dec 20, 2026 update

`SKILL.md` now holds the Dec 20 skill: the V2 moderation-safe ruleset plus the mandatory viral 45s blueprint (32 numbered micro-shots across 5 acts, a physical action chain in every 1.0–1.5s shot, reference-accurate form changes, draft-first on Higgsfield). the X research behind it is in [`research/x-pokemon-fight-research.md`](research/x-pokemon-fight-research.md).

## license

[MIT](LICENSE)
