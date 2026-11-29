---
verified: 2026-11-29
---


# UI kit

The components that make up Ohara's screens. Values reference the tokens in the [style guide](style-guide.md) and [`tokens.css`](tokens.css). The [mockups](mockups/) show them in context.

## Components

### Button

A rounded rectangle that says exactly what it does.

| Variant | Background | Text | Border | Use |
|---|---|---|---|---|
| Primary | `--clay` | `--on-clay`, Geist 600 | none | The one main action on a screen: "Sign in with GitHub", "Create GitHub App" |
| Secondary | `--bg-2` | `--ink`, Geist 500 | 1px `--line-strong` | Other actions: "Sign out" |
| Text | none | `--muted`, Geist Mono 13px | none | Small tools: "copy" |

- Height 44px, horizontal padding 20px, radius `--radius-control`. Small, in the top bar: 36px, padding 14px, radius `--radius-small`, 14px text.
- An optional 18px icon sits 10px before the label.
- Hover: primary turns `--clay-hover`; the secondary's border turns `--faint`; text turns `--ink`.
- Disabled: 55% opacity, `cursor: progress` while working ("Opening GitHub…").

```css
.button {
  display: inline-flex; align-items: center; justify-content: center; gap: 10px;
  min-height: 44px; padding: 0 20px;
  border: 1px solid transparent; border-radius: var(--radius-control);
  background: var(--clay); color: var(--on-clay);
  font: 600 15px var(--sans);
}
```

### Repository chip

Shows which repository the docs come from.

- Pill, `--border`, height 32px, padding 0 14px.
- Geist Mono 13px, `--muted`.
- A 13px lock icon before the name when the repository is private.

### Input

- Height 44px, padding 0 16px, `--bg-2` fill, 1px `--line-strong` border, radius `--radius-control`.
- Value in Geist Mono 14px, `--ink`. Placeholder in `--muted`.
- Label above it: Geist 14px 600, 8px gap.
- Focus: a 2px `--clay` outline with a 2px offset, as for every element.

### Command

A command to copy, in a setup step.

- `--bg-2` panel, `--border`, radius `--radius-panel`, padding 16px 20px.
- Geist Mono 14px, `--ink`. A long command wraps.

### Repository list

A single choice among repositories.

- `--bg-2` panel, `--border`, radius `--radius-panel`, up to 336px tall, then it scrolls.
- One 48px row per repository, padding 0 16px, separated by `--border`: a radio with `accent-color: var(--clay)`, 12px gap, the name in Geist Mono 14px, and a 13px lock icon after it when the repository is private.
- Rows are `--muted`. Hover and the chosen row are `--ink`.
- Above 6 repositories, an input filters the list by name.

### Menu search

- Sits at the top of the menu. Height 40px (44px on a phone), padding 0 12px, `--bg-2` fill, `--border`, radius `--radius-control`.
- A 15px search icon, then the input in Geist 14px. Placeholder "Search docs" in `--muted`.
- A `⌘K` hint (`Ctrl K` off Mac) in Geist Mono 11px, hidden on a phone. The shortcut focuses the field, Escape clears it.
- Typing filters the menu by page title and keeps the folders that lead to each match.
- Once typing pauses, the pages that match by their text and not their title follow, under an "In the text" label in JetBrains Mono 13px, `--muted`. Each is a menu item: the page title, then up to two lines of the matching text in Manrope 13px, `--muted`. Opening one clears the search.
- With no match by title or text: "No pages match “query”" in Manrope 14px, `--muted`.

### Menu item

| State | Style |
|---|---|
| Default | `--text`, Geist 14px, padding 8px 12px |
| Hover | `--ink` |
| Current | `--soft` background, `--ink`, weight 600, radius `--radius-control` |
| Current, nested | Same, with a 2px `--clay` bar over the guide line and square left corners |

### Menu folder

- A row with a 12px chevron in a 28px column, then the folder's title in Geist 14px 600, `--ink`. The title comes from the folder's index page, or from the folder name in sentence case.
- Clicking a folder without an index page folds or unfolds it. A folder with an index page links to it: opening the page unfolds the folder, clicking it again while there folds it. The chevron always folds or unfolds.
- When its index page is open, the folder row takes the menu item's Current style: `--soft` background, radius `--radius-control`.
- The chevron points down when open and turns -90° when folded.
- Children hang off a 1px `--line` guide line under the chevron, 18px in from the row. Nested pages are padded 14px from the line.

On a phone, every menu row is at least 44px tall.

### Count

The number of changes waiting for review, at the right end of the "Changes" menu item.

- Pill, `--clay-soft` fill, `#9a3412` text (`--link` is too light on this fill), 13px weight 600, at least 22px wide, padding 0 7px.
- Hidden when nothing waits.

### Badge

Says what a change does to a file: `changed`, `new page`, `removed`.

- Pill, `--clay-soft` fill, `#9a3412` text, 13px weight 600, padding 2px 12px.
- A 6px clay dot, 8px before the label.

### Breadcrumb

Geist Mono 13px, lowercase, segments joined by ` / `. Parents are `--muted` links. The current page is `--ink`.

### Page notice

Says what a reader should know before trusting a page. Sits at the top of the content, under the breadcrumb, and only when it has something to say.

- Panel with a 1px `--clay-line` border, `--clay-tint` fill, radius `--radius-panel`, padding 16px 20px, 32px before the page's H1.
- One line per fact, 14px, 8px apart. Each starts with what it is in `--ink` weight 600, then the detail in `--text`.
- A change waiting for review: "A change to this page is waiting for review:", then the change's title as a link to it.
- A stale page: "This page may be out of date:", then the reason. A code change's address becomes a link, "see the change".

### Code block

- `--tint` panel, `--border`, radius `--radius-panel`.
- Header bar: padding 12px 20px, bottom `--border`, Geist Mono 13px `--muted`. An orange dot and the language on the left, a "copy" text button on the right.
- Code: Geist Mono 14px, line height 1.7, padding 20px 24px, scrolls sideways.
- Highlighting: keywords `--link`, comments `--muted`, everything else `--ink`.

Inline code: Geist Mono 14px, `--tint`, `--border`, padding 1px 6px, radius `--radius-code`.

### Diagram

A ` ```mermaid ` block, drawn as a diagram.

- The code block's panel and header bar, with `mermaid` as the language. "copy" copies the Mermaid source.
- The diagram is centered, padding 24px, and shrinks to fit the content width.
- Nodes: `--bg-2` fill, `--clay` border, Geist 14px `--ink`. Clusters: `--soft` fill, `--border`. Lines and arrows `--muted`, edge labels `--text` on `--tint`.
- Mermaid loads only on a page that has a diagram. When the source doesn't parse, the block stays a code block.

### Quote

Geist 19px, `--ink`, with a 2px `--clay` bar on the left and 20px between the bar and the text.

### Task list

18px checkboxes with `accent-color: var(--clay)`, 12px before the text, no bullets.

### Table

Geist 15px. Header row weight 600 with a 1px `--line-strong` bottom border. Cells padding 9px 12px with a 1px `--line` bottom border. Wide tables scroll inside their own box.

### Page link (previous and next)

- Panel with `--border`, radius `--radius-panel`, padding 14px 18px, minimum width 180px. Hover: `--tint` background.
- Label (`previous`, `next`) in Geist Mono 13px `--muted`, the page title in Geist 16px 600 `--ink`.
- "Next" is right-aligned.

The list of changes uses the same panel, full width: the change's title, then a label with its number, who proposed it, and the date.

### Change card

One file of a change, shown as the page reads after it, with its unchanged sections folded.

- Card with `--border`, radius `--radius-card`, `--bg-2` fill, `--shadow-card`, 32px below.
- Header bar: padding 12px 24px, bottom `--border`, `--tint` fill. The file path in JetBrains Mono 13px `--muted`, its folders joined by ` / ` and the file name in `--ink`, and a badge on the right.
- Body: padding 32px, the page rendered as in the docs reader. Its H1 steps down to the H2 size and its H2 to the H3 size, and the lead reads as body text, so the change's own title leads the screen.
- A file that is not a page shows one sentence that sends to GitHub.

### Change fold

A run of three or more unchanged blocks, folded inside a change card. The page's title and the headings right above a change stay visible.

- A full-width button, 44px tall, padding 0 16px, 1px dashed `--line-strong` border, radius `--radius-control`, `--tint` fill, 20px below.
- A 12px chevron, then "Unchanged: Button to Menu folder", naming the first and last sections it holds, in JetBrains Mono 13px `--muted`, then "Show" in `--ink` on the right.
- Open, the chevron turns 90°, the label on the right says "Hide", and the folded text renders below.

### Change marks

What a change removes and adds, inside the rendered page.

| Mark | Style |
|---|---|
| Removed words | `--muted`, struck through in `--clay` |
| Added words | `--clay-soft` background, `--ink`, padding 1px 4px, radius `--radius-code`. 0.3em after removed words |
| Removed block | The whole block in `--muted`, struck through in `--clay` |
| Added block | `#fff5ee` panel with a 1px `#ffd9c2` border, radius `--radius-control`, padding 20px 24px. Inline code inside it is on `--bg-2` |

Words are marked in paragraphs, headings, lists and table cells. Code blocks and HTML show whole, as a removed block then an added one. A new page has no marks: its badge says `new page`.

### Change note

The description of a change, above its cards: `--soft` panel, radius `--radius-panel`, padding 20px 24px, 15px text, under the title "Why this changed" in `--ink` weight 600.

### Approval bar

The actions of a change, pinned 16px above the bottom of the window while the change is open.

- Panel with `--border`, radius `--radius-card`, `--bg-2` fill, `--shadow-card`, padding 12px 12px 12px 24px.
- One 14px sentence on the left, then a secondary "View on GitHub" button and the primary button, 12px apart. On a narrow screen the buttons wrap under the sentence.
- The sentence says what approving does: "Approving merges this change into `<repository>`." When GitHub refuses the merge, GitHub's reason replaces it, in `--error`.

### Status line

A 8px orange dot, 8px gap, then Geist Mono 13px `--muted`: `acme/handbook is private`, `first launch`. Sits 16px above a display headline.

### Card

Holds the sign-in and connect screens. 520px wide, padding 40px (24px on a phone), `--bg-2` fill, `--border`, radius `--radius-card`, `--shadow-card`.

### Avatar

32px circle, `--soft` fill, the GitHub avatar image or the first letter of the login in Geist 13px 600.

### Logo

See the [brand guidelines](brand.md#logo). In the top bar the mark is 30px with the wordmark.

## Screens

### Docs reader

| Region | Content |
|---|---|
| Top bar | Logo, repository chip, then avatar, login and "Sign out" on the right. 72px tall, 1px `--line-soft` below, white at 90% over a blur of the page behind it |
| Menu | Search, "Overview", "Changes" with its count, then one foldable group per folder. 280px, `--border` on the right |
| Content | Breadcrumb, the page notice when the page has one, H1, lead, page body, then "suggest a change on GitHub" and previous and next page links. Fills the rest of the page frame, padding 48px 64px |

On a phone the menu opens from a button in the top bar, covers the page and stops it from scrolling. Mockups: [`Main.dc.html`](mockups/Main.dc.html), [`Mobile.dc.html`](mockups/Mobile.dc.html).

### Changes

The open pull requests of the docs repository, in the docs reader's content region, at `/-/changes`.

- H1 "Changes", then a lead that names the repository and says that approving a change merges it.
- One page link panel per change, 12px apart, the latest change first.
- Nothing to review: one sentence in place of the list.

### Change

One pull request, at `/-/changes/<number>`.

- Breadcrumb `changes / #482`, the pull request's title as H1, then one row: a 32px avatar with the proposer's initial and "Proposed by **`<login>`** · `<date>`" ("Draft, proposed by" for a draft), a chip with the number of pages, and on the right a key of the two marks, "removed" and "added", when a page is changed. The agent's name follows the login when the change came through a coding assistant: "Proposed by **ada** with Claude Code".
- The change note with the pull request's description, when it has one.
- One change card per file.
- The approval bar. A secondary "See the code in api #482" button comes before "View on GitHub", only when the change comes with a code pull request. Its primary button is "Approve change", with a check icon. While the approval is sent, it is disabled and says "Approving…".
- A visitor who isn't signed in gets "Sign in to approve" as the primary button. A signed-in user without write access, or a draft, gets no primary button, and the bar's sentence says why.
- Once approved, a notice replaces the bar: "Approved and merged. The docs update in a moment.", with a link to the other changes. A change already merged or closed shows a notice in the same place.

### Sign in

Shown when the docs repository is private and the visitor isn't signed in. Logo top left. Below it, a centered card: status line, display headline "Sign in to read the docs", one sentence, primary button "Sign in with GitHub". Mockup: [`SignIn.dc.html`](mockups/SignIn.dc.html).

When a signed-in user can't read the repository, the same layout says "You don't have access", names their login and the repository, and offers a secondary "Sign out" button.

### Connect a coding assistant

Shown after GitHub sign-in when a coding assistant asks for access through MCP. Same layout as sign in: status line `signed in as <login>`, display headline "Connect <client>?", then one sentence naming the repository, the login it acts as, and the address it returns to in inline code, and a warning to connect only an app the user started. A primary "Connect" button and a secondary "Cancel" button sit side by side, 12px apart. Both are disabled while the answer is sent.

When the request has expired, the same layout says "This request expired" and asks the user to connect again from their coding assistant.

### Setup

Shown on first launch. Two columns: on the left the status line `first launch`, the page headline "Connect your docs repository" and one sentence on access, as a lead. On the right, two steps separated by `--border` rules and numbered `01` and `02` in Geist Mono 13px. The current step's number is `--link`.

- **01 Create and install the GitHub App:** the organization input and the "Create GitHub App" button. Once the app exists and isn't installed yet, a primary "Install on GitHub" button and a secondary "Check again" button, 12px apart.
- **02 Choose the docs repository:** once the app is installed, the repository list, then a primary "Use this repository" button and a secondary "Change repositories on GitHub" button.

Mockup: [`Setup.dc.html`](mockups/Setup.dc.html).

Once the docs repository is chosen, setup ends on a second page with the same layout: the status line `docs connected`, the headline "Connect your coding assistant" and one sentence on what assistants do. On the right, two steps, both current:

- **01 Add Ohara to your assistant:** one sentence, then the command that adds Ohara's MCP server to Claude Code.
- **02 Set up each project:** one sentence, the `/ohara:init` command, then a primary "Open the docs" button.

### Empty and error states

An H1 says what's missing, and one sentence says how to fix it. The docs states use the same layout as the docs reader content:

- No root page: "Add an overview page". Create a `README.md` at the root of the repository.
- Page not found: "This page doesn't exist". It may have been moved or renamed. Link to the overview.
- Change not found: "This change doesn't exist". The repository has no pull request with this number. Link to the changes.

When the server can't be reached, nothing of the docs reader can load, so this state uses the sign-in layout:

- Server unreachable: "Ohara can't be reached". Reload the page in a moment.
