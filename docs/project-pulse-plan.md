# Project Pulse implementation plan

## Goal

Build a lightweight, polished static dashboard that helps Mona's contributors quickly see active projects, owners, status, recent activity, priority or risk, and a short contributor-friendly summary. The page must open directly from the VS Code **Run Project Pulse Dashboard** launch configuration.

## Responsibilities

- **Orchestrator:** Coordinate phases, assign non-overlapping file scopes, manage dependencies, integrate the work, and verify the final dashboard and launch experience.
- **Planner:** Use this plan and the Project Pulse brief to identify requirements, dependencies, edge cases, and measurable validation checks. Do not implement the dashboard.
- **Designer:** Own the visual direction and styling implementation in `app/styles.css`. Ensure the UI is polished, responsive, accessible, and uses clear hierarchy, project cards, status badges, priority treatment, readable spacing, and stable `.dashboard` and `.project-card` hooks.
- **Coder:** Implement the app structure, data, and runnable preview configuration in the assigned files. Follow the data and selector contracts, keep behavior deterministic, handle errors explicitly, validate changes, and report any remaining risks.

## Implementation phases and file assignments

### 1. Confirm contracts

The Orchestrator confirms that all work follows `.github/project-pulse-brief.md` and the assignments below. The JSON data contract is a top-level `projects` array; each project includes `name`, `owner`, `status`, `recentActivity`, and `priority`. The document root and card selectors are `.dashboard` and `.project-card`.

### 2. Parallel foundation work

These tasks have separate file scopes and can proceed in parallel:

| Owner | File assignment | Work |
| --- | --- | --- |
| Designer | `app/styles.css` | Create the responsive visual system and component styling, including `.dashboard`, `.project-card`, status and priority treatments, spacing, typography, contrast, and visible focus states. |
| Coder | `app/project-data.json` | Create realistic, concise sample project records using the agreed top-level array and required fields. Keep statuses and priorities consistent with the visual states. |
| Coder | `.vscode/launch.json` | Add strict JSON launch configuration named **Run Project Pulse Dashboard**. Set its working directory to `${workspaceFolder}/app`, serve from `app/`, and open `index.html` rather than a directory listing. |

The CSS and data can be developed in parallel because they are independent files with contracts specified above. The launch configuration can also be prepared in parallel, but its runtime behavior must be checked after the page exists.

### 3. Build the page and integrate

| Owner | File assignment | Work |
| --- | --- | --- |
| Coder | `app/index.html` | Build the semantic page structure, use the exact title **Project Pulse**, link `styles.css`, load `project-data.json`, render the project records using the Designer's agreed selector and state hooks, and provide a clear loading or error message if the data cannot be loaded. |
| Designer | `app/styles.css` (integration updates only) | Review the rendered structure and adjust styling within the same file assignment for consistent hierarchy, responsive behavior, and accessibility. |
| Coder | `app/project-data.json` (integration updates only) | Correct any sample data needed to exercise status/priority styles or align with the rendered data contract. |

This phase follows the foundation work: the page needs the CSS hooks and JSON contract to integrate correctly. The Designer and Coder should coordinate selector names and state values before changing the shared experience; keep file ownership as assigned to avoid conflicting edits.

### 4. Integrate and hand off

| Owner | File assignment | Work |
| --- | --- | --- |
| Orchestrator | Review only | Check all four deliverables together, run validation, resolve integration issues through the assigned owners, and report the working launch steps and any limitations. |

The launch configuration's behavior depends on the completed page and therefore is verified after integration.

## Dependencies and parallel work decisions

- The Project Pulse brief is the source of requirements for content, data fields, and launch behavior.
- The data schema and stable CSS hook names must be agreed before the page is wired to data and styling.
- `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` may be started in parallel because each has a distinct file scope and defined contract.
- `app/index.html` depends on the CSS hooks and JSON shape; implement and integrate it after those contracts and foundation files are available.
- Final launch verification depends on all app files being present and integrated. Keep `.vscode/launch.json` owned by Coder and do not modify it concurrently with another task.
- The Designer owns styling; the Coder owns markup, data, and launch configuration. The Orchestrator owns coordination and review, not implementation.

## Validation expectations

1. Confirm `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json` exist at the assigned paths.
2. Check that the HTML title and visible heading say **Project Pulse**, the page links `styles.css`, and it loads `project-data.json`.
3. Confirm `.dashboard` and `.project-card` exist in the stylesheet and the project cards have clear status and priority presentation, readable spacing, rounded corners, and depth treatment.
4. Parse `app/project-data.json` as JSON. Verify it has a top-level `projects` array and every record includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
5. Parse `.vscode/launch.json` as strict JSON with no comments. Verify the launch configuration name is **Run Project Pulse Dashboard**, its working directory is `${workspaceFolder}/app`, and it opens `index.html` at the app URL rather than the server root.
6. Run **Run Project Pulse Dashboard** and confirm the browser shows the dashboard, project records render, and there are no console or network errors.
7. Inspect a narrow viewport and keyboard navigation. Confirm the layout remains usable, text and state indicators are distinguishable, focus is visible, and meaningful content has semantic structure.
8. Report validation performed, any checks unavailable in the environment, and any remaining issues to the user.
