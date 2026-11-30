# Speaking transcript sources

How each talk's cleaned reading transcript (`speaking/<slug>/reading.html`) is produced.

Regenerate: `python3 scripts/extract_readings.py`
Then build: `python3 scripts/build_speaking.py`

| Slug | Source | Notes |
|------|--------|-------|
| all-hands-on-deck | `all-hands-on-deck.docx` |  |
| avoid-sabotage | `avoid-sabotage.docx` |  |
| build-and-fight | `build-and-fight.docx` | Use second manuscript copy after Titus 2 note (closer to video cues); never both tabs. ALL-CAPS → h2; lists/strong preserved. |
| fear-to-faith-favor | `fear-to-faith-favor.docx` |  |
| from-confusion-to-obedience | `Confusion-Turns-to-Obedience.pdf` | PDF; section titles (Introduction, Review, Correcting, …) → h2. |
| from-fear-to-faith-again | `from-fear-to-faith-again.docx` |  |
| from-ignorance-to-repentance | `cues` | No full manuscript; cue-based reading. Flat paragraphs. |
| good-shepherd | `good-shepherd.docx` |  |
| guard-the-gates | `guard-the-gates.docx` |  |
| how-can-i-start-building | `how-can-i-start-building.docx` |  |
| learning-to-live-in-the-story | `learning-to-live-in-the-story.docx` |  |
| make-war-not-peace | `make-war-not-peace.docx` |  |
| signed-sealed-and-broken | `26-11-15 - Neh 10 - Nehemiah 10.docx` (Drive `1ZZ1-1aepo2iP3XG5Rxy2JKrgTsV1g8km`) | Manuscript; drop Worship Service Guide outline block; his section titles → h2. Light copy-edit. |
| confess-the-real-story | `cues` | Only a sketch outline exists (Doc `10XZWTS_ty3gkVBzG7XKf4b7zG8BhUUdHFkVsW6z_ZD0`); reading built from video cues, outline used for headings. |
| what-should-i-do-when-i-am-mistreated | `cues` | .pages manuscript unreadable; reading built from video cues; REST headings from the June 28 service-guide notes. |
| youre-responsible-for-results | `cues` | No manuscript on hand; cue/prior reading. |
| pray-lots-work-hard | `pray-lots-work-hard-from-cues.txt` | Cue-derived prose (docx was scripture-only). Flat paragraphs. |
| put-your-name-on-something | `put-your-name-on-something.docx` | First Draft only; skip outline/duplicates/Lord's Supper; short Title Case h2s; strip chrome. |
| resurrection-jesus-is-king | `resurrection-jesus-is-king.docx` | Second Draft only; strip draft chrome + meta outline list; consistent Title Case h2s. |
| who-can-stand-against-us | `who-can-stand-against-us.docx` |  |
| win-the-world-through-the-word | `win-the-world-through-the-word.docx` |  |

Heading mapping: Word `Heading1` / `Heading2` → `<h2>`; `Heading3` → `<h3>`; body → `<p>`.
Skip redundant Heading1 when it matches the page H1 title.

Page layout: YouTube `#yt-player` → **Transcript** (`reading-transcript`) → **Follow along** (`#transcript`).

Preview only: sync `speaking/` to `ncolestock/ncolestock.github.io`.
Never push `nathan.colestock.me` / production CNAME from this lane.
