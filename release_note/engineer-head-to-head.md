# Engineer head-to-head page

## December 5, 2026

- `5eff494` published the original scoreboard and embedding comparison. `11fe2b3` shortened the five review badges to “Passed” in the scoreboard and task details, and removed the Arrow and pandas parentheticals.
- The embedding chart, comparison labels, tooltip, accessible label and results table now use “base model.” Removed the two date labels, two chart subtitles and the note below the embedding table.
- The Codex CLI Review column now wraps at 28% of the desktop table width. Checked all five task panels and compared all scoreboard results, review explanations and embedding table values against the previous checkpoint at seven viewport widths from 320px to 1440px. See the [closed layout issue](../pending_issues/closed/p2-head-to-head-scoreboard-width.md).
- After `8245182`, the empty space below the introduction now holds the faceoff logo. The 960 × 480 WebP is centered beside the summary on desktop and above it on mobile. Browser checks at eight widths from 320px to 1440px confirmed the image loads at its original aspect ratio without overlap or horizontal overflow.
