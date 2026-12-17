# Project Pulse Dashboard Implementation Plan

## Project Pulse goal

Build a small, polished, contributor-friendly static dashboard that lets Mona's team quickly see active projects, owners, status, recent activity, priority or risk, and concise project context. The app must open directly at `app/index.html` through the VS Code **Run Project Pulse Dashboard** configuration.

## Ordered implementation phases

1. **Requirements and ownership review**
   - Orchestrator: confirm the brief, custom-agent responsibilities, repository patterns, and success criteria.
   - Planner: keep this plan as the source of truth and identify file boundaries before implementation.
   - No app files are changed in this phase.

2. **Content and data contract**
   - Coder owns `app/project-data.json`.
   - Add a top-level `projects` array; each item has `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Include representative active projects and varied but legible status/priority values.
   - This file establishes the field names and values consumed by the page.

3. **Information hierarchy and visual direction**
   - Designer advises on `app/index.html` structure and `app/styles.css` presentation.
   - Define the page hierarchy: exact **Project Pulse** title, dashboard summary or header, and a responsive card grid.
   - Specify deterministic hooks `.dashboard` and `.project-card`; include status and priority treatment, readable spacing, border radius, and shadow affordances.
   - Designer may prepare design guidance before implementation, but must not edit outside its assigned files.

4. **Static dashboard implementation**
   - Coder owns `app/index.html` and may implement the HTML structure, data loading, card rendering, and fallback/error behavior.
   - Reference `styles.css` and `project-data.json`.
   - Render visible cards using the exact `project-card` class and display `status`, `recentActivity`, and `priority` for every project.
   - Coder coordinates markup with Designer guidance; final styling remains in `app/styles.css`.

5. **Visual styling**
   - Coder or Designer owns `app/styles.css` through separate explicit assignment; the working plan reserves this file for visual implementation and responsive behavior.
   - Include `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, clear typography, readable contrast, and a mobile-friendly layout.
   - Use badges or semantic variants for status and priority without relying on color alone.

6. **Launch configuration**
   - Coder owns `.vscode/launch.json`.
   - Create strict JSON with a configuration named **Run Project Pulse Dashboard**.
   - Set `cwd` to `${workspaceFolder}/app`, execute `python3 -m http.server 5500`, and use `serverReadyAction` to open `http://localhost:%s/index.html`.
   - Verify that `%s` resolves to port `5500` and that the browser bypasses directory listing.

7. **Integration and validation**
   - Orchestrator verifies file ownership, dependencies, and the integrated result.
   - Run JSON parsing and static-page checks, then start and stop the launch configuration.
   - Confirm desktop/mobile presentation, accessible semantics, and direct opening of the dashboard.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/project-data.json` | Coder | Define the top-level `projects` array and complete project records. |
| `app/index.html` | Coder | Build semantic dashboard markup and render cards from the JSON data, with `Project Pulse` as the exact title and `project-card` card hooks. |
| `app/styles.css` | Designer-led, Coder-implemented unless the Orchestrator assigns otherwise | Create polished responsive `.dashboard` and `.project-card` styling, badges, and readable spacing. |
| `.vscode/launch.json` | Coder | Configure the runnable preview to serve `app/` and open `/index.html`. |

## Designer responsibilities

- Establish visual hierarchy, card density, status-badge treatment, priority affordances, responsive behavior, and keyboard/screen-reader-friendly markup guidance.
- Use clear contrast, consistent spacing, rounded corners, subtle shadows, and no decorative element that obscures project information.
- Ensure status and priority are distinguishable by text or icons, not by color alone.
- Review `app/index.html` and `app/styles.css` integration and report design decisions and remaining risks.

## Coder responsibilities

- Implement `app/project-data.json`, `app/index.html`, `.vscode/launch.json`, and any explicitly assigned styling.
- Keep JavaScript loading and rendering deterministic, explicit, and simple.
- Use the exact data contract and launch configuration values from the brief.
- Validate syntax and behavior, and report changed files and remaining risks without staging or committing.

## Dependencies

- `app/index.html` depends on `app/project-data.json` for project values and on `app/styles.css` for presentation.
- Card markup must match the JSON field names: `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` depends on `app/index.html` existing and is separate from app styling.
- Launch validation depends on successful static serving and successful index rendering.
- Final integration cannot be considered complete until all four files exist and agree.

## Parallel work decisions

- Data creation in `app/project-data.json` may proceed while Designer develops visual direction.
- After the data contract is established, Designer may work on `app/styles.css` while Coder works on `.vscode/launch.json`, because their file scopes do not overlap.
- Coder may also prepare `app/index.html` once the JSON field contract is fixed, but markup and styling integration should be reviewed together afterward.
- The Orchestrator may validate JSON and launch configuration independently while visual integration is reviewed, as long as no files are overlapping.

## Sequential work decisions

- Finish or approve the JSON contract before card rendering against it.
- Establish markup hooks before final styling so `.dashboard` and `.project-card` align with the rendered structure.
- Complete `app/index.html`, `app/styles.css`, and `app/project-data.json` before launch validation.
- Add `.vscode/launch.json` only after the app entry point is confirmed.
- Review integrated behavior before any git operation; git staging, committing, and pushing remain with the learner and are outside this plan.

## Edge cases

- Empty or malformed `projects` data: show an explicit, contributor-friendly fallback instead of a blank or broken dashboard.
- Missing optional fields or incorrect casing: avoid silent blank cards and fail clearly during validation.
- Unknown status or priority values: render text safely and use neutral styling rather than dropping the project.
- Very long project names or activity text: use wrapping/truncation rules that preserve owner, status, and priority context.
- Narrow screens: stack or reflow cards and maintain readable badges and spacing.
- Fetch/file restrictions: serve over the launch configuration instead of relying on direct-file-only behavior.
- Port conflict: use port `5500` as required and report the conflict rather than silently changing it.
- Accessibility: use semantic headings, readable labels, keyboard-safe markup, and contrast that does not depend on color alone.

## Validation expectations

- `app/project-data.json` parses as strict JSON and contains exactly the top-level `projects` array.
- Every project record includes all five required fields with non-empty values.
- `app/index.html` contains the exact title “Project Pulse,” links `styles.css`, loads or references `project-data.json`, and creates elements with class `project-card`.
- Rendered cards expose project name, owner, status, recent activity, and priority.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, responsive rules, and accessible contrast.
- `.vscode/launch.json` is strict JSON, names the configuration **Run Project Pulse Dashboard**, uses `cwd` `${workspaceFolder}/app`, executes `python3 -m http.server 5500`, and opens `http://localhost:%s/index.html`.
- Starting the launch configuration opens the dashboard itself, not a server directory listing.
- Desktop and mobile layouts remain readable, and the app has no console or network errors for normal and fallback cases.

## Open questions

- Should project status and priority use a fixed vocabulary (for example, active/blocked/completed and high/medium/low), or should the dashboard accept arbitrary display values?
- How many sample projects should be included, and should `recentActivity` be a short sentence or a timestamp-plus-summary value?
- Is concise in-card project summary content required beyond the brief's existing `recentActivity` and owner/status/priority fields?
- Should the data contract reject missing fields or render explicit placeholders for incomplete records?
- Should a compact no-results or loading state be included if JSON loading succeeds but contains an empty array?
- If port `5500` is unavailable, should the implementation use a documented fallback port or stop and report the conflict?
