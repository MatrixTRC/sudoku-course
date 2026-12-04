# sudoku-course
A browser-based Sudoku game for exploring and testing GitHub Copilot workflows.

Open [index.html](./index.html) directly in your browser. No installation or server is needed.

Fill the empty cells with digits 1 through 9. The shaded starting numbers are locked.

Select a numbered cell to highlight matching clues and answers. Select an empty cell, including one with only pencil notes, to clear the highlights. Keyboard focus also selects cells.

Toggle **Notes: On** to record multiple candidates in an empty cell. Enter a digit again to remove it; Backspace or Delete clears the notes in that cell. Clear an existing answer before adding notes. Toggle **Notes: Off** to enter a final answer, which clears that cell's notes.

**Undo** reverses the most recent answer or pencil-note edit, including restoring notes cleared by an answer. Press it repeatedly to undo earlier edits. It is disabled when there are no edits to undo.

**Check Solution** ignores notes and reports **Incomplete** until every cell has an answer, then reports **Incorrect** or **Solved**. **Reset** asks for confirmation before clearing your entries, notes, feedback, and undo history. Choose **Cancel** to keep them.
