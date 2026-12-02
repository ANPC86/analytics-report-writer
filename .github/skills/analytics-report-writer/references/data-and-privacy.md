# Data and privacy

This skill covers how a page is designed and written. It does not decide what data
may be read, where it may go or who may see it. The organisation's rules and the
project's own instructions decide that, and they win over anything here.

## Before reading data

- Read the project's instructions and any data classification that applies.
- Use the data source you were pointed at. Do not build another route to the data and
  do not copy production records into a working folder to make a preview easier.
- If the only way to preview a page is with restricted data, say so and review the
  source instead. Label that review as source only.

## While building

- Design and review with synthetic data: invented values that have the same shape as
  the real ones, including the awkward cases (zeros, gaps, outliers, long names,
  partial periods).
- Keep the "Synthetic data" badge on a page until its numbers are real and approved
  for the audience.
- Never put credentials, tokens, connection strings, internal host names or personal
  identifiers in a page, a fixture, a screenshot or a prompt.
- A single-file page makes no network requests. Keep it that way, so opening it
  discloses nothing.

## Before sharing

- A page that leaves the team is checked by a person first: every name, number and
  claim against its source, and what the details reveal in combination.
- Screenshots carry what was on screen. Check them like any other copy.
- This skill never publishes, emails or uploads. A person does that.
- Never commit a work page, or a `reader-preferences.md` that quotes colleagues, to a
  public repository or a fork of one.

## Examples and training material

- Use invented people, companies and figures, and say on the page that they are
  invented.
- Do not base an example on a real colleague, customer or incident closely enough to
  be recognised.
