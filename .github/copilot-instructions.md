# Repository instructions

## Structure and running
- This is a standalone Sudoku game. `index.html` contains the markup,
  inline CSS, fixed puzzle, board rendering, and all gameplay JavaScript.
- Open `index.html` directly in a browser with JavaScript enabled.
  No installation, build, or server is required.
- Keep changes small and preserve the dependency-free runtime.
- Validate HTML with `npx --yes htmlhint@1.9.2 index.html`, matching
  the GitHub Actions check for pull requests targeting `main`.

## Gameplay to preserve
- Keep shaded starting numbers locked and unchanged.
- Normal entry accepts one digit from 1–9 per editable cell.
- Notes mode toggles multiple distinct candidates in unanswered cells.
  Re-entering a candidate removes it; Backspace/Delete clears the notes.
- Keep notes separate from answers. Entering an answer clears that
  cell's notes; an existing answer must be cleared before adding notes.
- Check Solution ignores notes: report Incomplete for missing answers,
  Incorrect for repeated digits in any row, column, or 3×3 box,
  and Solved for a valid completed board.
- Reset requires confirmation and clears answers, notes, and feedback,
  but preserves clues. Cancellation changes nothing.
- Editing a cell clears stale validation feedback.
- Preserve responsive square cells, keyboard/mobile input, visible focus,
  accessible cell labels, the Notes toggle state, and status announcements.

Update README instructions when gameplay changes, and verify affected
interactions in a browser; HTML linting does not test gameplay.
