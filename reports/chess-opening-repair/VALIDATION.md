# Series redesign validation — 2026-11-29

- Replaced the drill UI with a static first issue of “내 체스, 한 장면씩”.
- Two actual-game explanations, each with before/after boards and one concrete action; deeper examples are optional.
- No JavaScript, quiz, mandatory step controls or external display dependencies.
- Validated all 6 displayed positions and the actual/illustrative move sequences with python-chess.
- Validated SVG XML, unique definition IDs, semantic figure captions and series metadata.
- Preserved other reports and added the series hub, issue manifest and editorial instructions.
- Local browser preview relay unavailable; deployed browser verification follows publication.
- Exact 320/360/390/430 viewport emulation has not been verified. Existing environment disables browser DevTools; no protection was bypassed.
