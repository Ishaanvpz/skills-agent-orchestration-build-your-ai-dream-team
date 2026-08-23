# Project Pulse implementation plan

## Summary
Project Pulse is a dashboard experience for tracking project health, priorities, status moments, and delivery indicators. The implementation should feel polished and coherent from the first load, with a clear visual hierarchy, deterministic UI hooks, and a lightweight data layer that can be previewed locally in a Codespace.

This plan assigns the work across the custom agent team:
- Orchestrator: leads sequencing, dependency management, and final integration
- Planner: define the plan, risks, and validation criteria
- Designer: shapes the UX, layout, and styling
- Coder: builds HTML/CSS/JSON-driven behavior and runnable preview support

## Team responsibilities

### Orchestrator
- Break the work into phases and keep file ownership clear.
- Coordinate Planner, Coder, and Designer tasks without overlap on shared files.
- Ensure dependencies are respected before the Coder or Designer begins the next phase.
- Validate the final dashboard integration and report blockers or risks.

### Planner
- Research the repo and task requirements before implementation begins.
- Define the ordered delivery plan and identify technical and design dependencies.
- Call out edge cases, validation needs, and work that can be parallelized.

### Designer
- Define the visual system for the Project Pulse dashboard.
- Shape the composition for project cards, statuses, priorities, and spacing.
- Ensure accessibility, readability, and responsive behavior.
- Create the dashboard polish expected by the product brief.

### Coder
- Build the page structure and data-driven rendering logic.
- Implement styling hooks and behavior in the application files.
- Add launch support in the workspace so the dashboard can open in a browser from a Codespace.
- Validate the page loads correctly and the dashboard remains deterministic.

## File assignments

### 1. `app/index.html`
- Owned by the Coder with design guidance from the Designer.
- Purpose: page structure, dashboard sections, semantic containers, and project presentation scaffolding.
- Responsibilities:
  - Create the markup for the dashboard shell and layout regions.
  - Add placeholders or containers for project cards and status metadata.
  - Ensure the document is clean, deterministic, and easy to style.

### 2. `app/styles.css`
- Owned by the Designer with implementation support from the Coder.
- Purpose: visual design system for the dashboard.
- Responsibilities:
  - Add deterministic CSS hooks such as `.dashboard` and `.project-card`.
  - Define spacing, typography, colors, status badges, card styles, and responsive layout.
  - Keep the page polished and visually recognizably like Project Pulse.

### 3. `app/project-data.json`
- Owned by the Coder.
- Purpose: data source for project cards, priorities, health, and status values.
- Responsibilities:
  - Include realistic project entries and fields for key dashboard metadata.
  - Keep the content structured and easy to render into cards or summary blocks.
  - Support deterministic display without runtime dependence on a backend.

### 4. `.vscode/launch.json`
- Owned by the Coder.
- Purpose: local preview configuration for the dashboard in a Codespace.
- Responsibilities:
  - Set the launch configuration to open `index.html` from the `app` folder.
  - Keep the configuration deterministic and consistent for the learner experience.

## Dependencies

- The HTML structure depends on the project data model being defined before final rendering is wired in.
- The CSS depends on the final structure and class names in `app/index.html` so the layout and styling align.
- The preview configuration depends on the app being organized under `app/` and being ready to open from the workspace root.
- The Designer and Coder may work in parallel only after the dashboard structure and class naming contract are agreed.

## Parallel work decisions

### Parallelizable work
- The Designer can begin the dashboard visual system in `app/styles.css` while the Coder defines the project data file in `app/project-data.json`, as long as the class names and data fields are agreed beforehand.
- The Coder can wire up `app/project-data.json` and `.vscode/launch.json` in parallel once the basic app structure is known.

### Sequential work
- `app/index.html` should be created before the final CSS pass so the design has the correct structure and hooks.
- The final rendering integration should occur only after the HTML structure and data model are both stable.
- The launch configuration should be finalized after the app layout is in place and the preview path is confirmed.

## Implementation phases

### Phase 1: Plan and interface contract
1. Confirm the dashboard goals, required sections, and status information.
2. Define the HTML structure and naming conventions for card classes and dashboard sections.
3. Confirm the data shape expected in `app/project-data.json`.

### Phase 2: Data and preview support
1. Create the project data file with realistic project metrics and status entries.
2. Add the launch configuration so the app can open in a browser from the workspace.

### Phase 3: UI implementation
1. Build the dashboard structure in `app/index.html`.
2. Apply the visual system in `app/styles.css`.
3. Ensure projects render clearly with status badges, priorities, and readable spacing.

### Phase 4: Integration and validation
1. Verify the HTML, CSS, and JSON are consistent and loaded as expected.
2. Check the dashboard looks polished and complete on first load.
3. Confirm the preview configuration opens the dashboard rather than a directory listing.

## Validation expectations

The work is successful when all of the following are true:
- The dashboard presents a clear, polished Project Pulse screen.
- Project cards are readable and visually distinguishable by status and priority.
- The app loads via the Codespace preview configuration without manual file navigation.
- `app/index.html`, `app/styles.css`, and `app/project-data.json` work together coherently.
- The page remains deterministic, responsive, and accessible.
- The final result reflects the intended Product Pulse aesthetic and information architecture.

## Risks and open questions
- If the project data shape is not agreed early, the Designer and Coder may create mismatched selectors or fields.
- If the launch configuration is deferred too long, preview validation may be delayed.
- If the dashboard is treated as a bare HTML dump instead of a polished product screen, the visual quality will not meet the brief.

The Orchestrator should resolve these risks by keeping file ownership and phase sequencing explicit from the start.
