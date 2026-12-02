# analytics-report-writer

A skill for AI coding assistants that designs, writes and reviews analytics reports,
dashboards, step-by-step guides and teaching presentations. Each page it produces is
one HTML file that opens in a browser with no install, no build step and no network
access.

It is adapted from a private skill for analytics reports. Project names, private data
and the feedback log were removed, and the design preferences were edited into general
defaults. The starter page, the teaching-page guidance and the examples were written
for this repository. Every example in this repository uses invented data.

## What is in the repository

| Path | What it is |
| --- | --- |
| `.github/skills/analytics-report-writer/SKILL.md` | The skill: when to use it and the steps it follows |
| `.github/skills/analytics-report-writer/references/` | What the skill reads when a task needs it: house defaults and a feedback log, chart and wording choices, rules for single-file pages, teaching pages, data and privacy |
| `.github/skills/analytics-report-writer/references/dashboard-design/` | A third-party design reference, included unmodified under its MIT licence. See [Credits](#credits). |
| `.github/skills/analytics-report-writer/assets/page-shell.html` | The starter page every page begins from: light and dark themes, menu, phone layout, print, Present mode |
| `.github/agents/report-writer.agent.md` | Optional custom agent that always works through the skill |
| `examples/` | Four example pages built from the shell, all with invented data |

## Examples

Download the repository, then open these files in a browser. GitHub shows their
source, not the rendered page.

| File | What it shows |
| --- | --- |
| [`examples/skill-walkthrough.html`](examples/skill-walkthrough.html) | A teaching presentation: what a skill is, seven new terms, how the parts fit together, setting it up, a day in the life of one analyst, what to do when it goes wrong |
| [`examples/training-review.html`](examples/training-review.html) | A report on one training session: headline numbers against the previous session, per-exercise changes, a heart-rate trace, and a written note kept apart from the measured facts |
| [`examples/cash-flow-sankey.html`](examples/cash-flow-sankey.html) | A flow (Sankey) diagram of where a quarter's money went, with a ranked breakdown and the exact ledger |
| [`examples/workbook-walkthrough.html`](examples/workbook-walkthrough.html) | A guide that takes a learner through a spreadsheet workbook sheet by sheet, with a small interactive preview of its key calculation |

In any of them: the arrow keys move between screens, **Present** hides the menu and
enlarges the type for a shared screen, **Theme** switches light and dark, and
printing gives every screen in order.

## Set up on a work computer

### Before you start

Check that your organisation allows outside files on the machine and allows agent
skills in the editor. Five facts that usually matter for that decision:

- The repository is MIT licensed, including the third-party reference it carries.
- It contains text files only: Markdown, JSON, HTML, two licence files and a Git
  settings file. Copying it installs nothing. The HTML files carry their own
  JavaScript, which runs when you open one.
- The skill is a set of instructions for an AI agent. When you use it, the agent can
  write files and run commands in your project with the permissions you give it, and
  your request goes to the AI service your organisation provides.
- One third-party reference file, `qa.md`, describes installing a browser test tool,
  creating test accounts and changing a request header. `SKILL.md` authorises none of
  these, and tells the agent to install nothing without the reader's approval. No
  technical control enforces that.
- The HTML pages load nothing from the network. There are no web fonts, script
  libraries or trackers.

You need Visual Studio Code with GitHub Copilot chat. Use the Copilot plan your
organisation provides.

### 1. Get the files

On the repository page choose **Code**, then **Download ZIP**, and extract it. The
extracted folder is named `analytics-report-writer-main`. Run the commands below from
the folder that contains it.

On a work computer, use the ZIP. A clone keeps a link to this public repository, so a
later push could publish your work. On a personal computer you can clone instead:

```text
git clone https://github.com/ANPC86/analytics-report-writer.git analytics-report-writer-main
```

### 2. Copy the skill folder

Copy the whole `analytics-report-writer` folder from `.github/skills/` to one of two
places. The folder name must stay exactly `analytics-report-writer`, because it has
to match the `name` in `SKILL.md`.

| You want it in | Copy the folder to |
| --- | --- |
| One project | `<your project>/.github/skills/analytics-report-writer/` |
| Every project on this computer | `~/.copilot/skills/analytics-report-writer/` (on Windows, `%USERPROFILE%\.copilot\skills\analytics-report-writer\`) |

PowerShell, for every project:

```powershell
New-Item -ItemType Directory -Force "$HOME\.copilot\skills" | Out-Null
Copy-Item -Recurse -Force ".\analytics-report-writer-main\.github\skills\analytics-report-writer" "$HOME\.copilot\skills\"
```

macOS or Linux, for every project:

```bash
mkdir -p ~/.copilot/skills
cp -R analytics-report-writer-main/.github/skills/analytics-report-writer ~/.copilot/skills/
```

You can also open the extracted folder in Visual Studio Code to try the skill with no
copying. Do not build real reports there. Keep work pages, and the feedback log the
skill writes, in your organisation's own project.

### 3. Check that the editor sees it

Open the Chat view and type `/`. The list should include `analytics-report-writer`
with its description. If it does not:

- Confirm the path. The file must be at `.../skills/analytics-report-writer/SKILL.md`.
- Confirm the folder name and the `name` line in `SKILL.md` are identical.
- Reload the window.
- On a managed computer, ask whether agent skills are enabled by policy.

### 4. Ask for a page

Set the chat mode to Agent and send a request with three parts: what the page is
for, who reads it, and where the material is.

```text
/analytics-report-writer Build a one-file HTML report that shows why late orders
rose over the last four weeks. It is for the Thursday operations meeting on a
shared screen. Use the sample rows in data/sample-orders.csv. Tell me the page's
one question and the headline numbers before you build.
```

The assistant writes an `.html` file in your project. Open it in a browser.

### Optional: the custom agent

Copy `.github/agents/report-writer.agent.md` into your project's `.github/agents/`
folder to get a **report-writer** entry in the agent picker. It does the same work
as naming the skill with the slash.

### Other assistants

The skill folder follows the common Agent Skills layout. Claude Code reads it from
`.claude/skills/analytics-report-writer/` in a project or
`~/.claude/skills/analytics-report-writer/` for every project.

### What has been checked

An AI assistant made these checks from screenshots and calculations. No person has
done a reading test of the pages.

| Item | Status |
| --- | --- |
| Folder locations, the `SKILL.md` fields and the slash command | Taken from the Visual Studio Code documentation as read on 2026-12-01. Product behaviour can change. |
| The four example pages | At least one screen of each rendered in Chrome at 1440 px and 375 px in both themes, and the screenshots inspected. The main totals on the three data pages were re-added separately. |
| Printing | The three data pages printed to PDF from Chrome and inspected in part. Collapsed "show the answer" blocks print collapsed. |
| Grayscale | One screen each of the flow diagram and training review pages inspected with colour removed. The other two pages have not been inspected this way. |
| Phones, other browsers, screen readers | Not tested. 375 px was checked in a desktop browser. |
| Colour contrast of the shell's tokens | Calculated for both themes against the page and panel backgrounds: text at least 4.5:1, marks and control edges at least 3:1. Grid lines and dividers are not included. |
| Claude Code folder locations | Not tested with this copy of the skill |
| Loading the skill in Visual Studio Code on a managed computer | Not yet tested |

## More requests to try

```text
/analytics-report-writer Turn docs/onboarding-notes.md into a walkthrough page for
a new analyst. They know Excel and have not used our reporting database. Use the
teaching-page order and include a day in the life.
```

```text
/analytics-report-writer Review reports/weekly-summary.html. Mark each block of
text keep, shorten or move, and say what the eye lands on first, second and third.
Do not change the file yet.
```

```text
/analytics-report-writer Build a short presentation that teaches the team how to
use the meeting-notes skill in .github/skills/. Explain the new terms, show the
steps for one real task and end with a self-check.
```

## Making it yours

- **Look.** Every colour is a token at the top of `assets/page-shell.html`, with a
  light and a dark value. Change the tokens there and every new page follows.
  Recheck contrast after a change, and look at the result yourself; a calculation
  is not a reading test.
- **Preferences.** `references/reader-preferences.md` holds the house defaults and a
  feedback log. When you accept a change as a standing preference, the assistant
  appends it there with the date and your words.
- **Updating.** To take a newer copy of this repository, replace the skill folder
  but keep your own `reader-preferences.md`. It is the one file that becomes yours.

## Design position

- A page answers one question, and says the answer before the first chart.
- Colour never carries meaning alone. Series also differ by line pattern, marker
  shape and a direct label.
- Every headline number can be found or re-added from the table on the same page.
- Measured facts and written interpretation are kept apart and labelled.
- The skill asks for a page to be checked as rendered, at phone and desktop width, in
  both themes, in grayscale and in print, before it is called done.
  [What has been checked](#what-has-been-checked) says how far the examples here meet
  that.
- Pages are built and reviewed with synthetic data until real data is approved for
  the audience.

## Privacy

All people, organisations, sessions and figures in `examples/` are invented. The
skill itself grants no permission to read, publish or send anything. See
`references/data-and-privacy.md`.

## Credits

The `references/dashboard-design/` folder is the
[dashboard-design skill](https://github.com/abdiraimov-otabek/dashboard-design-skill)
by Otabek Abdiraimov, MIT licensed, included unmodified at commit `b813324`. By its
own account it distils shipped dashboards and the published work of Stephen Few,
Edward Tufte, Apple's chart design sessions and others into working rules. Where this skill departs from it, `SKILL.md` says so.
Details and the licence text are in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Licence

MIT for this repository's own files. See [LICENSE](LICENSE). Third-party files keep
their own licence.
