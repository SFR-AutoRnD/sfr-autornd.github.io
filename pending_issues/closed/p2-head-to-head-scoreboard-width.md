# P2 · Head-to-head scoreboard column and badge widths

At a 1440px viewport on `5eff494`, the Codex CLI Review column occupied 460px of the 1166px scoreboard. At 320px, the unbroken first-row result badges extended beyond their cells.

Fixed in `11fe2b3`. The desktop review column takes 28% of the table (326px at the same viewport). Mobile badges wrap within their result cells. Chromium checks from 320px to 1440px found no cell overflow.
