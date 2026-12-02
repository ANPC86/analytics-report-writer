# Single-file pages

The deliverable is one `.html` file that a colleague can open from a shared drive, an
email attachment or a repository, with no install, no build and no network.

## Rules

1. **One file.** Styles and script are inline. Charts are inline SVG drawn by hand or
   by a small script in the page. Images, if any, are embedded.
2. **No external requests.** No web fonts, script libraries, analytics or remote
   images. Use the system font stacks in the shell. A page that needs the network
   will break behind a proxy and can leak that someone opened it.
3. **Start from the shell.** Copy [page-shell.html](../assets/page-shell.html). It
   already provides the tokens for a light and a dark theme, the menu, routing, the
   phone layout, print styles and the components below. Change content first and
   styling only when the content needs it.
4. **Every colour is a token.** Add a new colour as a token with a light and a dark
   value, then check its contrast in both themes.
5. **The page works without the script.** With JavaScript off, every section shows in
   order. Printing shows every section, so the page can be saved as a PDF.
6. **Label synthetic data.** The shell has a "Synthetic data" badge. Keep it on any
   page whose numbers are invented. Remove it only when the numbers are real and the
   reader is allowed to see them.

## How the shell works

| Part | What to know |
| --- | --- |
| `<section class="page" id="..." data-title="..." data-group="...">` | One screen. The script builds the menu and the phone picker from these attributes. Add a section and the menu updates. |
| The address bar | `#id` opens that screen. An id inside a section opens its section and scrolls to it, so links between screens are ordinary links. |
| Left and right arrow keys | Move between screens, except while the reader is typing or using a control. |
| Present | Hides the menu and enlarges the type for a shared screen. Escape leaves it. |
| Theme | Follows the device, then cycles auto, light, dark. The choice is stored in the browser only. |
| Print | Shows all screens without the menu, each starting on a new page, in the light palette. |

## Components in the shell

| Class | Use it for |
| --- | --- |
| `.lede` | The one- or two-sentence answer under the heading |
| `.kpis` and `.kpi` | Headline numbers: label, value, one baseline |
| `.callout`, `.callout.check`, `.callout.risk` | A note, something to verify, something that can go wrong. The word and the border shape tell them apart. |
| `.steps` | A numbered sequence, one action per step |
| `.cmd` with a `data-copy` button | Text or a command the reader will copy |
| `details.reveal` | A self-check answer. Never a fact the reader must not miss. |
| `.tablewrap` and `table` | Exact values after the visual. Use `class="num"` for numeric columns. |
| `.panel`, `.grid` | Grouped content and responsive columns |

## Charts in a single file

- Draw with inline SVG and a `viewBox`, so the chart scales with its column.
- Use the series tokens `--s1`, `--s2`, `--s3` and `--hist`. Give each series its own
  line pattern and marker shape as well as its colour, and label it directly at the
  end of the line where there is room.
- Put a `<title>` and `role="img"` with an `aria-label` on the SVG, and follow the
  chart with a table of the same values.
- Keep data in one array near the top of the script, with the expected totals in a
  comment, so a reviewer can re-add them.
- Marks that respond to hover must respond to focus and touch too.

## Before you call it done

- Opened at 375 px and 1440 px. No sideways scroll on the phone width except inside a
  table wrapper.
- Both themes, grayscale and print preview looked at.
- Every link and menu entry opens the right screen. Arrow keys work. Tab order is
  sensible and focus is visible.
- The browser console shows no errors.
- No text was copied from a restricted source into the file. See
  [data-and-privacy.md](data-and-privacy.md).
