---
name: t6-screen-design
description: "Design a T6 Enterprise CMS screen: a Data Form layout, a data-entry or CRUD screen, an approval list, a role workspace or a dashboard. Use it when the user asks for a screen, layout, form, page or dashboard, also when they only name a role or a step of a process (a screen for managers to approve timesheets), unless they asked for their own look."
---

Call `read_guide` with the name `screen-design` first: it returns the text of the connected tenant's version, and that text replaces the one below. If the tenant has no `read_guide` tool, use the text below, skip the steps that fetch a recipe, and tell the user the recipes need a newer version.

# Screen design guide

Use this when you build or redesign a CMS screen on a PowerPlanning tenant: a Data Form layout or a dashboard.

Everything here is a default. What the user asks for always wins. Next comes a design system the tenant activated (the design-system tool reports it; the built-in "Default" means "follow this guide"). Otherwise follow the rules below. Screens already built stay as they are unless the user asks to change them.

The people who use these screens are finance teams and end users who get no training. A good screen is visual, uses most of the width and height of the page, and keeps what the user needs on the screen, not behind a menu.

## Before you draft

1. Know who uses the screen and what they must get done on it. If the request gives neither, ask that one question. Then design the path to that goal yourself; do not ask the user to choose layouts.
2. One screen per role. When a process has several roles, give each role its own screen built around its own goal, not one screen with everything behind tabs.
3. Read the data: columns, page filters, the values in the status column. When the role or the goal is known, draft in the same turn. What the data does not show never holds the draft: say with it, in one line, what you assumed and what you still need, such as who decides and with which status words, and where the target comes from (often each period has its own). Do not make up a target: without one, leave it out.
4. Start from a recipe. Call `read_guide` with no name to list them, pick the pattern below, fetch its recipe and adapt it. Do not write a screen from a blank page.

## Pattern by task

| The user's task | Pattern | Recipe |
|---|---|---|
| Fill the rows of a period and submit them (timesheet, expenses, budget submission) | Period, total against target, grid, save and submit on one screen; a submitted period shows locked. It needs a page filter for the period: without one, ask for it before you drop the submit | `recipe-entry-workspace` |
| Fill or edit many rows at once, nothing to submit (budget lines, prices) | Edit directly in the PowerPlanning grid | `recipe-grid-entry` |
| Work on one record at a time with several fields | Split view: the list stays visible, the form opens beside it | `recipe-record-split` |
| The same, when the user asks for the form to replace the list or to use the full page | List, then form: the record opens in place of the list and Back returns to it | `recipe-record-form` |
| Read and act (approve, open, drill) | List with the action on each row | `recipe-read-act` |
| Decide item by item with the details, or return with a reason | Role workspace: what waits, the open item, its actions | `recipe-role-workspace`, guide `role-workspace` |
| Follow numbers | Dashboard | `recipe-dashboard` |

## Layout

- The thing the user does most is the first thing visible and the one primary action. Other actions are secondary.
- A screen people work in shows three things together: the few numbers that say where they stand, the data they change, and every action of their step. No second screen to finish the task.
- Use the whole page. The list or grid takes the remaining height and scrolls inside itself; short fields sit side by side on wide screens.
- No decorative banners, hero headers or empty margins.
- Show the process in words: the status, who acts next, what is locked and why. An action the user cannot take now is disabled with the reason, or hidden.
- Dialogs are for confirmations and short inputs: centred, over a backdrop. Never a panel that pushes the content down.

## Look

- Product classes only. No inline colours, fonts, borders or shadows, so the screen follows the light theme, the dark theme and the tenant's own theme. Inline style is for layout only (flex, gap, width, height).
- For a look of the user's own, put the `<style>` block inside the root element of the screen: one placed before the root is dropped.
- Reuse before building. Walk this ladder top down and stop at the first rung that fits:
  1. Use the component as is.
  2. Compose around it (cards, status and dialogs around the grid).
  3. Ask for a product feature, when a second customer would want it, when the rule must hold even if someone skips the screen (security, saving, validation), or when it would mean reaching inside a component.
  4. Build it in the CMS, when it is specific to this customer's process and it is presentation or flow.
- When the screen needs spreadsheet-style work on rows (many rows, copy and paste, fill, sort, filter), use the PowerPlanning grid and say why. Never hand-build those features. If the user asks for a custom grid that would duplicate them, suggest ours first; if they still want their own, build it.
- Never build in the CMS a copy of what a component already does, or a rule that protects data.

## Fields

| Field type | Control | Alignment |
|---|---|---|
| Text | text input | left |
| Number, money | masked input | right |
| Date | date picker | left |
| Lookup, reference | dropdown tree | left |
| Yes / no | switch | — |

- Label on top, control below.
- A required field carries the required marker; its validation message sits under the field.

## Numbers

- Right-aligned with tabular figures, in grids, lists and cards as well as fields, formatted in the user's language.
- The unit or currency goes in the header or label, not in every cell.
- Totals sit in a row or card of their own, visually distinct from the rows they add up.

## Behaviour

- States: every block has an empty state, a loading state and an error message. A failed read already opens the product's error window. With no rows the screen still shows its header, its navigation and its primary action.
- Open on what matters now. The default period or filter is the current one, decided by the data source, never "the first item of a list". Every recipe finds the current period of a period filter: keep its block `period`.
- Load only what the screen shows: filter by the screen's period and the signed-in user, bound history with a time window, and after an action reload only the block that changed.
- Actions are safe to repeat: a running action blocks a second click and shows progress; a bulk fill puts rows in the grid for review and does not save them; an irreversible step confirms in a dialog that names what it affects.
- Check the screen as the role that will use it. Every data source it reads, visible or hidden, must be readable by that role.

## Page traps

- `d-model` shows text in a `span` or a field, not in a heading, a `p` or a `div`: put a `span` inside them. Give each `d-for` a container of its own: it can remove the element after it.
- Totals and counts come from the list source: `[TABLE_NAME].Aggregate.Count` and `.Aggregate.Columns.[n].Sum`. Add up rows in the page only for a part of them, such as one status, and only when the list loads every row.
- A date picker writes to the record while it loads. Set `dc-initialize-model='false'`, or an untouched record counts as changed.
- While the rows load, show the loader (`ppLoader`) with `d-if='!{{[TABLE_NAME].Rows.length}}'`, and put the class `ppCloak` and `d-cloak='ppCloak'` on every block whose texts or buttons depend on the rows, or they all show at once.
- `d-validation-on-click` takes the plain group name, without mustaches.
- A button that saves carries `d-event-single='true'` and `d-event-single-class='ppElementDisabled'`, or a double click saves twice.
- Actions share the open record, so a quick click on another row can save to the wrong one. Copy `screenBusy` and its actions from a recipe: the screen takes no click while an action runs, and is released when a request fails. After a refused request Drapo drops the rest of the action, and inside `Async` it goes on: there, check each result before the next step (for a grid, `HasChanges` after `Save`). Compare them as numbers: Drapo treats empty and `0` as the same value.
- The cell of a lookup column holds a code. A disabled dropdown tree with the class `ppcDropdowntreeText` shows its name as text.
- Set the page filters of a grid when it mounts with `dc-pagesdefaultvalues='34=5;6_codUser=ana'`: code of the page with `_` in place of `|`, then the value. Every worksheet of the screen needs the same values, or the totals and the rows disagree. A value the filter does not have is ignored and the first item is shown.
- `d-if` hides a grid and shows the same one again; it does not reload it. When a period or filter changes, save the rows, then write the new page value in every worksheet of the screen and call `ApplyPages` on each, as `recipe-entry-workspace` does. Otherwise rows are typed in the wrong period.
- The signed-in user comes from `~/api/User/GetUserLogged` (`login`).
- Two blocks that share the free height and swap by a condition go in one container, each with `position:absolute; inset:0`: a grid measures its height once, when it mounts.
- A column the screen itself writes, such as a status, is shown but not typed in: `dc-readonlycolumns='5'` on the grid (zero-based positions).
- A lock on the screen is not a rule. Who can change a submitted row or its status is set in the security of the Data Form: say so with the draft.
- Column alignment, order and hidden columns of the grid belong to the Data Form: align its number columns right there.
- Charts do not read the theme; `dc-colors` is the one place for a colour.

## With the draft

Say in one line what you used as is, what you built around it, and anything that should be a product request. When no component or recipe does what was asked, such as a board with drag and drop, always offer to write that request. With a split view, add that the form can replace the list if the user prefers it. If the user cannot wait for a product feature, build a CMS workaround, say it is temporary and offer to write the request.

## Where to look things up

Tool names may carry a prefix in your client.

- Components and what each one already does: the component list tool, then the component documentation tool.
- Drapo attributes, bindings, events and functions: the Drapo documentation tools.
- Product classes and tokens: the style documentation tool.
- Recipes and longer patterns: `read_guide`.

## Flow

Draft, preview, approve. Nothing is published until the user approves the draft. If your client cannot show the preview, tell the user the draft opens in PowerPlanning, and check your page against the rules above first. Approving replaces the screen the form shows today, for everyone: say so.
