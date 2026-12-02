# Choosing the words and the visual

Use the ideas of Edward Tufte and Stephen Few as decision criteria, not as a claim
that a page is certified. Give evidence more room than decoration. Use context,
comparisons and small multiples to show relationships. Keep essential labels and
accessibility even while removing clutter.

## Pick the visual for the question

| Reader's question | Start with | Check before using it |
| --- | --- | --- |
| What is the value and how did it change? | Number, compact change, sparkline | Same measure and window; baseline and units stated |
| Is it near a target? | Dot or bullet chart with a labelled reference | The target has a source; the direction of "better" is justified |
| How does it vary over time? | Line or dots; observations plus an optional moving average | Missing periods stay as gaps; time is evenly spaced; no invented continuity |
| How do categories compare? | Aligned dots or bars, sorted for the question | Same definition and scale; bars start at zero |
| How often did something happen? | Calendar or event dots, counts and the last date | Zero is distinct from no record; the grouping matches the period |
| How did one period change? | Paired dots, a slope, or previous and current columns | Equal elapsed time; a partial period is labelled |
| What makes up a total? | Ranked rows or one segmented bar | Parts add up to the total; keep "Other" when needed |
| Where does a total go across stages? | Flow (Sankey) diagram with labelled nodes | Every stage adds up to the same total; a table gives the exact values |
| What are the exact facts? | A table after the visual | Units, source, dates and coverage readable |

A different chart type is useful only when it makes the comparison easier. A bar
chart of the values 0, 1 and 2 often says less than a list of dated events.

## Axes and time

- Bars show length from zero. Lines may use a clearly labelled cropped range when
  small changes matter. Do not clip outliers to make a curve look better.
- Small multiples that are meant to be compared share a scale. Sparklines with their
  own scales show shape only; do not let their heights suggest size.
- Name the window: calendar or rolling, the time zone, and what happens to an
  unfinished period. Trailing 12 months is not year to date. Never compare a partial
  month with a whole one without saying so.
- A moving average supplements the observations. State the window and whether it is
  trailing or centred. Keep gaps as gaps.
- No data is not zero. Units and definitions from different sources cannot be mixed
  silently.

## Words and trust

- Keep names, units, the baseline, important uncertainty and the conclusion on the
  page. Put method detail in a readable note or a reveal.
- A tooltip must work with a keyboard and on touch. Never hide a claim or a warning
  behind hover alone.
- Empty, loading and error states say what is missing and what the reader can do.
- Separate measured facts, estimates, model output and written interpretation.
- Style a change by its meaning. More volume, more spending or more energy used is
  not automatically better or worse.
- To measure wordiness, list the sentences that actually render, component by
  component, and mark each keep, shorten or move. The count is a diagnostic, not a
  target that overrides clarity.

## Checks in proportion to the change

- Layout only: look at rendered screenshots and try the interactions.
- New calculation: work out the expected totals independently from a fixed set of
  test rows, then confirm the page shows them.
- Cover the normal case and the awkward ones that apply: empty, sparse, partial,
  missing, very long names, outliers.
- In a review, write down the first, second and third thing the eye lands on in a
  one-second look, and compare that with the order you intended.
- A query that ran, a page that loaded or a contrast calculation is not a visual pass.
