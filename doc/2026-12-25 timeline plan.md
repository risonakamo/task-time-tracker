Plan has been implemented. Do not rely on this document to reflect the current state of the system anymore, check the codebase instead.  Do not continue to add to this document.

# Timeline visualization plan

## Goal

Add a timeline page at `/timeline` that visualizes task entries recorded by Task Time Tracker. Add a link at the bottom of the existing main page so users can open the timeline and return to the main page.

The attached screenshot is a visual reference for a compact timeline grid: labels on the left, dates across the top, and bars in rows. Its sample labels and timeline rules are not application requirements; the timeline rules below come from the user's request and clarifications.

## Existing app context

- The web client is Svelte 5 + TypeScript under `task-time-tracker-web/web`.
- `web/html/index.html` is currently the only Vite HTML entry. `web/pages/main/main.ts` mounts `main.svelte`.
- Add the timeline HTML entry at `web/html/timeline/index.html` and its Svelte/TypeScript entry under `web/pages/timeline/`, following the existing page structure. Register the nested HTML file as a Vite multi-page input so the build emits `build/timeline/index.html`.
- The Go server serves the generated `task-time-tracker-web/build` directory and provides `GET /task-state`. The response contains `allTasks: TimeEntry[]` as well as the main page's day containers.
- A `TimeEntry` has `id`, `title`, `timeStart`, `timeEnd`, and `duration`; timestamps are Unix seconds. A running task has an unset end and negative duration.
- Task entries are currently ordered newest first in the backend. The timeline must explicitly sort chronologically for grouping and display.
- Fiber's static middleware is configured with its default index name, `index.html`. The generated `build/timeline/index.html` should therefore be served for `/timeline/`; `/timeline` may redirect to the slash form as a directory URL. Verify direct navigation and refresh against the built app. Add an explicit Go route only if this static directory-index behavior does not work in the running app.
- Because the HTML entry is nested one directory below `web/html/`, use the correct relative path from `web/html/timeline/index.html` to its page entry under `web/pages/timeline/` (or a suitable root-relative Vite path). Check emitted asset URLs in the built HTML.

## Confirmed behavior

### Groups and hierarchy

- A title beginning with one or more `#` characters followed by a space is a group heading. `#title` without a space is an ordinary leaf title. The heading marker and its following space are removed from the displayed group title.
- A heading with no text after its marker is a valid group with a blank title.
- Every heading occurrence creates a distinct group row, even when another group has the same title. Group rows are never merged by title.
- A `#` heading is a container for one or more tasks or nested groups. It should not be an empty organizational row in normal use; even a short group contains at least one child item. The visualizer must still handle empty groups defensively.
- A group starts at its heading entry and ends when a subsequent group heading at the same or a higher level starts, or at the end of the data. (Here “higher” means closer to the root: `#` is higher than `##`.)
- Heading rows do not use the heading entry's own time span. A group with descendant items shows one continuous bar from the first item's start through the last item's end. A group with no items still appears as a row but has no bar.
- A deeper heading nests under the currently active group only when its level is lower in the hierarchy (has more `#` markers). If the next heading is at the same or a higher level (same or fewer markers), it does not nest and closes the prior group at that level and its descendants.
- Heading levels need not be consecutive. For example, `#` followed by `###` nests `###` under `#`; `###` followed by `##` makes `##` a sibling of `###` under the nearest still-active shallower parent. Do not synthesize visible placeholder groups for missing levels.
- Nested headings can organize repeated low-level work. For example, a `#` group can contain `## data 1` and `## data 2`, each with `processing`, `processing`, and `cleaning` leaf entries. Repeated leaf entries remain separate bars on one row within their own immediate group.
- If the oldest data does not begin with a heading, create an automatic blank-title top-level group at the start. Entries before the first explicit heading belong to it. If the data starts with a heading, do not add this implicit group.

### Leaf rows and bars

- Leaf titles are unique only within their own group (their nearest containing group). Same-title leaf entries in one group share one row and each occurrence is drawn as its own bar. Same-title entries in different groups remain on separate rows.
- Each leaf bar uses that entry's own start and end. Overlapping entries must remain visible and must not be dropped or merged accidentally.
- Display older rows nearer the top. A group's age is based on the first descendant item; an empty group still retains its chronological position based on its heading occurrence. A leaf row's age is based on its earliest occurrence.

### Running task

- A running entry extends from its start to the current time, but its displayed duration is capped at 10 minutes: its end is `min(now, start + 10 minutes)`. Update the displayed end as time advances while the page is open.
- Give the active task's bar a striped background so it is distinguishable from completed entries.

### View and time display

- Initially fit the timeline to all items in the data.
- Initially show all rows collapsed (top-level rows only; nested contents are revealed by expanding their parent group).
- Display date and time labels in the user's local timezone.
- Parse `#` as a heading only when at least one whitespace character follows the marker sequence, or when the title ends immediately after the markers. Thus `# ` is a blank group, while `#title` is a leaf title.

## Data interpretation and implementation notes

Process entries oldest-first by `timeStart`, with a deterministic tie-breaker such as original API order and then ID. Parse each entry into either a group heading (`headingLevel`, display title) or a leaf entry. Preserve the original title and entry ID; parsing is for visualization only and must not mutate stored task data.

Build a heading stack. On a heading at level `L`, pop active headings whose levels are greater than or equal to `L`; then attach the new group to the remaining active heading of the nearest shallower level, or to the root if none exists. Push the new group. A leaf attaches to the most recently opened group, or to the implicit initial blank group when that group was created. This supports skipped levels without adding placeholder rows and naturally leaves empty group nodes in the tree.

For each group, compute the bar from the earliest descendant leaf start to the latest descendant leaf end, as one continuous interval. Do not include the group heading entry's own timestamps. If there are no descendant leaves, omit the bar. For an ongoing leaf, compute the displayed endpoint using the 10-minute cap above. Use these effective endpoints when computing group bars.

Within each group, group leaf entries by exact displayed leaf title after trimming surrounding whitespace; each entry remains an independent bar. Do not merge rows across groups. Order group and leaf rows using the chronological rules above while keeping children under their parent.

## Timeline layout and interaction

- Use a left-hand label column and a horizontally scrollable date/time grid, matching the attached reference at a high level.
- Theme the page to feel consistent with the existing main page, reusing its colors, typography, spacing, and general visual style where practical.
- Fit the initial horizontal range to the earliest start and latest effective end across all entries. Define a sensible minimum width for very short or single-time datasets so the chart remains usable.
- Use actual timestamps for bar positions, not just calendar-day buckets. Format tick labels in local timezone.
- Give bars an accessible label or hover detail containing the title and start/end times. Use a distinct striped treatment for the active task bar.
- Group rows should be keyboard-operable expandable controls with an expanded/collapsed indicator and `aria-expanded`.
- Provide an empty state when there are no tasks, and a clear way back to the main page in addition to the main-page link into the timeline.

## Suggested implementation steps

1. Add `web/html/timeline/index.html`, its corresponding entry under `web/pages/timeline/`, and register the HTML file in Vite's multi-page build. Confirm it emits `build/timeline/index.html` and is served by Fiber at `/timeline/` (including direct load and refresh).
2. Add the main-page navigation link and timeline back link.
3. Create a pure transformation helper that sorts entries, parses headings, builds the nested tree, groups leaf rows within each group, and computes group spans.
4. Build the timeline grid and expandable nested rows, including the local-time axis, fit-to-data scale, empty groups, and striped active-task bar capped to 10 minutes.
5. Handle overlapping intervals, equal timestamps, no-descendant groups, empty data, running entries, and titles with/without heading whitespace.
6. Check the page in the existing app and run the project's normal build/type checks.

## Remaining implementation details

The product behavior above is settled. The implementing agent can choose practical UI details such as tick interval, colors, exact label formatting, minimum chart width, and whether a separate zoom/filter control is useful. Preserve fit-to-all-data as the initial view and local timezone display.

## Acceptance checklist

- `/timeline` opens directly and after refresh.
- Main page has a working link to `/timeline`; timeline has a way back.
- Timeline styling feels consistent with the existing main page.
- Initial view fits all data and has all groups collapsed.
- Oldest groups/rows appear at the top; bar placement follows timestamps in local time.
- A repeated leaf title shares a row only within its own group and displays every occurrence as an individual bar.
- Repeated group titles remain separate rows; empty groups remain visible without bars.
- A group bar continuously spans its first descendant item through its last descendant item; the heading entry's own time is ignored.
- A group ends at a same-level or shallower heading, or at end of data. Deeper headings nest; skipped heading levels do not create placeholder groups.
- Data before an initial heading appears inside an implicit blank-title group, but no implicit group is added when the first entry is already a heading.
- `# title` and `#` are headings; `#title` is a leaf title.
- A running task extends toward now for at most 10 minutes and has a striped bar.
- Overlapping intervals remain visible.
