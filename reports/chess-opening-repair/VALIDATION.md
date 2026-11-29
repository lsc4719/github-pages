# Validation — 2026-11-29

- Reconstructed the three game excerpts from Chess.com analysis pages read in this conversation.
- Validated all 33 displayed positions and every transition with python-chess. Alternative branches are explicitly illustrative rather than engine-best lines.
- JavaScript syntax passed `node --check`.
- Verified the deployed report and home listing in Chromium.
- Verified actual replay, both alternative branches, branch selection, end-of-line disabled controls, and answer feedback in the deployed UI.
- Inspected SVG pieces and arrows visually. Piece definitions are unique per board.
- At native browser zoom 200% (681 CSS px viewport) and 400% (340 CSS px viewport), inspected one-column layout and measured no horizontal page overflow. All three control groups fit their containers at the narrower width.
- Exact 320/360/390/430 px viewport emulation was not available: browser DevTools is disabled by the environment. The local preview relay was unavailable, so visual verification used the deployed page. No protection was bypassed.
- Browser zoom was restored after validation.
- Initial deployment workflow: https://github.com/lsc4719/github-pages/actions/runs/46260688085 — success.

Chess terminology: at 10…gxf6 the b- and g-files are half-open for Black, because White still has b2/g2 pawns. After 14.bxc3, b becomes fully open; g remains half-open. The report distinguishes this from a fully open file.
