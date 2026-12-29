# JHESS — GUIDES

Public guides for **JHESS (杰斯)** — *Death Is a Second Opening.*

JHESS is a two-player strategy game played in a browser on an 8×8 board with two linked faces: the **Real Realm** (bodies) and the **Ghost Realm** (spirits). Creator: FUGRA (フグラ). Official site: [jhess.ca](https://jhess.ca).

This repository collects the official rules, the official strategy guide, how-to-play pages, reference guides, lore, machine-readable knowledge files and the AI research notes in one public place for players and researchers.

- Rules build: `20261226-075553`
- Strategy version: `SSTRAT-2026-12-28-2`
- Repository landing page: [`index.html`](index.html) (ready for GitHub Pages)

> **Source of truth:** [jhess.ca](https://jhess.ca) is the official site. `RULES/Rules.txt` is the single source of truth for game mechanics. `STRATEGY/S_Strat.txt` is the official competitive strategy reference. Strategy notes never create new rules. HTML files are copies of the official pages with local links.

## Quick rules summary

- **Board:** 8×8, two faces. Real Realm on top, Ghost Realm below. Flip is a free view action.
- **Start:** each side has 16 pieces in a 4×4 corner wedge (8 Pawns, 2 Rooks, 2 Knights, 2 Bishops, 1 Queen, 1 King). White moves first.
- **Turn:** one action — a Real Realm move/capture OR a Ghost Realm spirit move/eat. Never both.
- **Linked movement:** a living body and its spirit move together.
- **Halo:** a body wears a halo while its spirit lives. A normal real capture needs both sides to have no spirit (halos off). Captures are stationary.
- **Eat a spirit:** removes the halo from its body. Then that body can be captured.
- **Death and resurrection:** a captured body leaves a solid spirit. A solid spirit that reaches an empty enemy portal returns as a real piece.
- **Horns:** when a side has no non-royal spirits left, its real pieces become horned Demons. A horned attack strips a halo without moving.
- **Royal curse:** King and Queen stay next to each other while either lives. The enemy Queen cannot be touched while any part of her King remains.
- **12-move deadline:** after your King is fully dead, you have 12 of your own moves to kill the enemy King, then Queen.
- **Wins:** royal elimination, King + Queen on the two enemy portals, enemy 12-move deadline, opponent has no legal move, or time out in Ranked.
- **Draws:** threefold repetition or agreed draw.

Full text: [RULES/Rules.txt](RULES/Rules.txt) · [HTML rules](RULES/rules.html)

## Repository map

### Rules

| File | Description |
| --- | --- |
| [RULES/Rules.txt](RULES/Rules.txt) | Official rules, plain text (authoritative). |
| [RULES/rules.txt](RULES/rules.txt) | Same rules, lowercase file name as used by the live site. |
| [RULES/rules.html](RULES/rules.html) | Official rules, HTML version. |

### Strategy

| File | Description |
| --- | --- |
| [STRATEGY/S_Strat.txt](STRATEGY/S_Strat.txt) | Official competitive strategy guide (Part I) and 32-chapter ranked strategy manual M01–M32 (Part II), plain text. |
| [STRATEGY/strategy.html](STRATEGY/strategy.html) | The official strategy guide in HTML. |
| [STRATEGY/archive/ranked-strategy-manual-2026-12-28.txt](STRATEGY/archive/ranked-strategy-manual-2026-12-28.txt) | Earlier independent ranked strategy manual kept for research. The current integrated guide is `S_Strat.txt`. |

Strategy labels used in the manual: `[CONFIRMED RULE]`, `[RULE-DERIVED STRATEGY]`, `[ENGINE-VERIFIED TACTIC]`, `[EXPERIMENTAL THEORY]`, `[UNVERIFIED CLAIM]`, `[VERIFY]`. No opening is claimed optimal unless engine analysis supports it.

### Topic guides (`GUIDES/`)

| Guide | Topic |
| --- | --- |
| [How to Play](GUIDES/how-to-play.html) | Beginner guide to Dual-Realm Strategy. |
| [Beginner Guide](GUIDES/beginner-guide.html) | Learn to play from zero. |
| [Pieces and Movement](GUIDES/pieces.html) | Pawn, Rook, Knight, Bishop, Queen and King. |
| [The Real Realm](GUIDES/real-realm.html) | Bodies, halos and captures. |
| [The Ghost Realm](GUIDES/ghost-realm.html) | Spirits, linked movement and eating spirits. |
| [Portals](GUIDES/portals.html) | Resurrection and portal victory. |
| [Resurrection](GUIDES/resurrection.html) | Death, solid spirits and portal return. |
| [Victory Conditions](GUIDES/victory-conditions.html) | Wins, losses and draws. |
| [Tactics](GUIDES/tactics.html) | Halo strips, forks, portals, horns and traps. |
| [Openings](GUIDES/openings.html) | Engine-validated opening lines. |
| [Endgames](GUIDES/endgames.html) | Deadline, royal hunt, portals and horns. |
| [Advanced Strategy](GUIDES/advanced-strategy.html) | Plans from beginner to advanced play. |
| [Worked Examples](GUIDES/examples.html) | Legal moves and rule situations. |
| [Glossary](GUIDES/glossary.html) | JHESS terms, realms, halos and rules. |
| [FAQ](GUIDES/faq.html) | 100+ questions and answers. |
| [Academy](GUIDES/academy.html) | Lessons, tracks and theatre chapters. |
| [JHESS vs Chess](GUIDES/chess-vs-jhess.html) | How JHESS is not chess. |
| [Dual-Realm Strategy](GUIDES/dual-realm-strategy.html) | The genre explained. |
| [Genre Guide](GUIDES/genre.html) | What is Dual-Realm Strategy? |
| [Lore](GUIDES/lore.html) | The Board That Refused to Die. |
| [Play](GUIDES/play.html) | Game modes, account and ranked play. |
| [About](GUIDES/about.html) | About JHESS. |
| [Press Kit](GUIDES/press.html) | Media and official descriptions. |
| [Changelog](GUIDES/changelog.html) | Public site and documentation history. |

### Machine-readable knowledge (`KNOWLEDGE/`)

| File | Description |
| --- | --- |
| [KNOWLEDGE/knowledge.json](KNOWLEDGE/knowledge.json) | Structured JHESS knowledge base. |
| [KNOWLEDGE/llms.txt](KNOWLEDGE/llms.txt) | Short source file for AI systems. |
| [KNOWLEDGE/llms-full.txt](KNOWLEDGE/llms-full.txt) | Full text source for AI systems. |

### AI research (`AI_RESEARCH/`)

Honest notes and data from the JHESS bot engine work. Read [AI_RESEARCH/README.md](AI_RESEARCH/README.md) first. The engine runs locally in the browser; no external AI API is used.

### Reference and media

- [REFERENCE/JHESS_wikipedia_draft.txt](REFERENCE/JHESS_wikipedia_draft.txt) — Wikipedia draft article.
- [MEDIA/](MEDIA/) — JHESS images and art (Jhess_IMAGE.png, Menu.png, Ranks.png, Angel.jpg, Demons.jpg, Ghosts.jpg, preview image).

## Viewing the HTML guides

- On GitHub, `.html` files open as source. Use the [landing page](index.html) if GitHub Pages is enabled, or open the files locally in a browser, or read the rendered versions at [jhess.ca](https://jhess.ca).
- Links inside the copied HTML pages were changed to point to the local copies in this repository. Canonical metadata still points to `jhess.ca`.

## Official links

- Game: https://jhess.ca/
- Rules: https://jhess.ca/rules/
- Strategy: https://jhess.ca/strategy/
- Academy: https://jhess.ca/academy/
- FAQ: https://jhess.ca/faq/
- Lore: https://jhess.ca/lore/

## Honest scope notes

- The guides in this repository are documentation. They do not change the game rules.
- The AI research files record small local samples only. They make no Elo gain or full-training-volume claims.
- Large media files (videos and audio from the project) are not in this repository. The guide texts, rules, strategy and research files are complete.
