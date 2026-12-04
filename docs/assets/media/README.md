# Wiki game illustrations

The original illustration set consists of local crops and animation exports of Monster Fusion Masters, captured on 2026-10-16. Later additions are dated below.

- `color-lab-guide.png` is a 1600 × 1200 screenshot of the actual Color Lab interface, captured locally on 2026-11-02 (Asia/Taipei) for the bilingual guide. It uses an isolated browser and local demonstration authentication responses, with no production account or match data. It shows the palette library, basic controls, seed, advanced-settings entry, color code, COPY / LOAD / SAVE COLOR, and practice board.

- `board`, `tiles-*`, `connection-*`, `score-*`, and `move-*` use the actual game's board and tile renderer. They are controlled demonstration positions, not recordings of another player's private match.
- `move-connect`, `move-close` and `move-chain` (GIF and WebP stills) were re-recorded on 2026-12-04 (Asia/Taipei) with the same positions and framing, using the current renderer with only the placement impact squeeze turned off, so no tile is shown compressed. Drop, closure color and score-eye animations are unchanged. Frames are sampled every 80 ms and identical frames are merged.
- `connection-dead.webp` was re-captured on 2026-12-04 (Asia/Taipei) with the same position and framing after the game stopped graying DEAD regions: the tiles keep their white material and only the red boundary edge marks the DEAD exit.
- The seven tile families include the arrangements and center connections displayed by the in-game deck. Illustrated variants are not deck quantities.
- Closure samples were checked by the game's scoring logic: 2 / 3 / 4 / 5 / 6 / 7 distinct tiles earn 1 / 2 / 4 / 7 / 10 / 14 points. Number labels are HTML overlays on the original cropped image.
- `rank-*` uses the current game's CLASSIC badge renderer and effects. The game's public season metadata confirmed `classic-rank-v1` / `CLASSIC` for Season BETA on the capture date. Placement is a separate static status, not a seventh official tier.
- `original-tabletop-2020.webp` is a lightweight WebP export of the author's supplied photograph of the original 3D-printed Monster Fusion Masters V1 tabletop game. It replaces the modern digital-board screenshot in the homepage origin section.
- Other details are crops of the existing public Showcase images: `battle.png`, `lobby.png`, `room.png`, `color-lab.png`, and `showcase-cover.png`. Screens show demonstration data.
- WebP stills support reduced motion, paused playback and no-JavaScript reading. Three GIFs contain the move sequences. Six animated WebP files preserve the badge frame sequences with a smaller download.

No game renderer source, gameplay implementation, account credentials or private capture tools are included. `manifest.json` records dimensions, frame counts and the scoring samples for verification.
