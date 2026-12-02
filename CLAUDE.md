# CLAUDE.md

Notes for Claude when editing this repo. ChatGPT never reads this file.

Last updated 2 Dec 2026, at repo version 3.0.1.

## What this repo is

The instruction set ChatGPT reads before rendering Singapore interiors from floor plans or photos. Kiian (SG Launch Homes) runs it in ChatGPT image generation. The runtime is ChatGPT, so START-HERE plus one style file must be enough to run.

Sister repo: kiianlow/interior-reimagine-workflow (restyles real room photos). Shared rules (Singapore context, captions, room types, shelter) are copied, not linked. When you change one, list it in the handback so Kiian can decide whether to port it.

## Rules for edits

- START-HERE holds every rule. No other file repeats a rule. Templates and examples may show a rule in use.
- Keep the layout flat. Raw links in START-HERE and in Kiian's saved kickoff depend on it.
- Never touch the core principle: architecture is locked, styling changes. Marketing accuracy wins over looks.
- Keep the 3-attempt cap and the regenerate versus edit split.
- Free tools only.
- House style for every file: short active sentences, no em dashes, no semicolons, no hype or filler, UK spelling (colour, centre). validate.py enforces the punctuation.
- When a plan reading changes in the worked example, update the JSON geometry too and rerun fov.py.

## Deploy

1. `python3 validate.py`. It must print PASS.
2. Bump the version in START-HERE (Version line, handshake, Run Summary), README, this file, the worked example and a new CHANGELOG entry.
3. Commit and push to main with git. Never use the GitHub web uploader. It flattens folders and cannot delete files.
4. `python3 validate.py --online` after the push. Raw GitHub can serve a cached copy for a few minutes.
5. Purge the mirror: open https://purge.jsdelivr.net/gh/kiianlow/interior-render-workflow@main/START-HERE.md and check that https://cdn.jsdelivr.net/gh/kiianlow/interior-render-workflow@main/START-HERE.md shows the new version line.

## Decisions

Claude Code made these 12 calls in the 3.0.0 audit on 18 Nov 2026 without asking. [K] Kiian, 2 Dec 2026: accepted Claude's suggestions, all 12.

1. Kitchen counter in the worked example: one straight run on the shelter side, a short return near the entrance. It is staging, so it can be swapped.
2. Version 3.0.0, not 2.1.0, because the run sequence gained the Unit Check stop.
3. Unit Check once per unit, not per room. "check first" in the kickoff forces a stop on any room.
4. Flat layout kept. Folders would change every raw link and the saved kickoff. The only folder is .github, for the check.
5. The jsDelivr mirror replaces the GitHub blob fallback. The blob page is 251 KB of page markup.
6. Camera marker HTML tool (brief item P2-1) not built. Phone or Preview markup does the job.
7. HANDBACK.md stays in the audit folder, not in this public repo.
8. START-HERE runs to about 3,100 words, up from about 1,500. The spatial method needs the room, and more files would add fetches. validate.py caps it at 3,300.
9. Prompt length: style, light and quality under about 120 words. Spatial and furniture fields are exempt. The whole prompt stays under about 450 words.
10. Style Lock: no cove lighting without a false ceiling. Lamps are warm 3000 K, not 4000 K.
11. Style 01 renamed Modern Minimalist Singapore, since the index offers it for HDB.
12. Shelter: freestanding storage only, door and vents clear, nothing fixed. This is stricter than SCDF, which allows shallow removable fixings. The CHANGELOG cites SCDF.

Plan reading in the worked example: the Main Bedroom entry passage takes its extra 0.5 m on the Bedroom 2 side, with D8 on the plan-down side in line with the corridor. [K] Kiian, 2 Dec 2026: accepted Claude's reading.

## Open items

- The worked example was checked against the plan image on 19 Nov 2026. Its three fixes are in 3.0.1. The Main Bedroom passage side is settled (see Decisions), but the worked example still lists it under Uncertain with an "est" tag. At the next version bump, move it out of Uncertain and check the depth of Bedroom 2, which this reading makes about 0.5 m shallower over the passage. Every other "est" value and Uncertain item is still open.
- No field test of 3.0.x in ChatGPT yet. Unknown: whether ChatGPT applies the heading table and the k values reliably, and whether it reads a camera marker.
