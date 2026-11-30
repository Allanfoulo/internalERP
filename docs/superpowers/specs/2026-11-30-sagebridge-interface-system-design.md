# Sagebridge interface system design

## Purpose

Bring every Sagebridge route into one coherent finance product interface. The existing dashboard and overview establish the visual starting point; the work removes route-specific visual systems without changing user workflows, data, permissions, or routes.

## Product mode and visual direction

- Mode: Operate. The interface prioritizes financial work, scanning, clear state, and predictable controls.
- Brand: Sagebridge blue remains the single product accent. It marks primary actions, selected navigation, links, focus, and meaningful data state.
- Surfaces: neutral workspace background, white content surfaces, subtle border or shadow elevation, and one radius family.
- Typography: the existing Inter-based product type scale remains in place, tuned through shared tokens rather than page-specific sizes.
- Motion: brief state feedback only. Pages do not need decorative entrance sequences.

## Shared system contract

### Shell

All authenticated routes use the current sidebar and header shell. The shell defines page padding, desktop content width, mobile behavior, and the active section indicator.

### Page frame

Every signed-in route uses a shared page frame with:

1. a title and concise supporting context;
2. an optional action area for the primary route action;
3. a consistent main-content grid;
4. predictable vertical spacing between page sections.

The existing full-width blue banner treatment is removed from accounting and report pages. A data page earns colour through statuses, alerts, charts, and actions, not by colouring the page header.

### Reusable patterns

The implementation establishes shared components or classes for:

- Page header and action row
- Section heading
- Surface/card container
- Filter and toolbar row
- Form section and form action bar
- Table wrapper, status badge, empty state, loading state, and error state
- Back link and detail-page header

The shared pattern owns spacing, border, radius, typography, interactive states, and mobile stacking. Individual pages supply only their content and route-specific actions.

### Auth screens

Login, sign-up, verification, password recovery, password reset, and not-found states use a public Sagebridge shell. It shares the product mark, colour tokens, controls, form spacing, text hierarchy, feedback surfaces, and responsive behavior with the authenticated app while remaining focused and distraction-free.

## Migration scope

### Primary workspace routes

- Dashboard, sales, purchases, banking, reports, customers, suppliers, accounting, settings, and administration.
- Their list, detail, report, and create/edit routes.

### Auth and utility routes

- Authentication, validation, password recovery/reset, and not-found pages.

### Component groups

- Layout, dashboard, sales, purchases, suppliers, settings, customer, and shared UI components that create visible surfaces or controls.

## Route application rules

### Dashboards and reports

Use a page header, metric grid, chart/data surfaces, and a secondary action area only when it improves an actual task. Metric cards use the same label, value, comparison, and icon treatment across dashboard, sales, purchases, banking, and reports.

### Lists and tables

Use one table wrapper, toolbar, filter density, row hover treatment, pagination area, and status badge vocabulary. Tables remain horizontally usable on small screens through responsive composition, avoiding clipped controls or accidental horizontal page scrolling.

### Forms and create/edit pages

Use a detail header with a back link, grouped form sections, standard field spacing, consistent validation feedback, and a stable action bar. Primary save/create actions have the same placement and button treatment across invoice, quote, account, customer, supplier, and user forms.

### Financial status

Success, warning, overdue, draft, destructive, selected, and neutral states use semantic tokens rather than direct, page-specific colour strings. Each badge has readable text and a consistent treatment across invoices, journals, reconciliation, tax, suppliers, and reports.

## Accessibility and responsive requirements

- Controls have visible keyboard focus and clear disabled/loading states.
- Body and helper text remain legible against their surfaces.
- The sidebar, header, page actions, filter rows, forms, tables, and dialogs adapt structurally at narrow widths.
- The system covers empty, loading, success, warning, error, and selected states rather than styling only the populated desktop state.

## Implementation sequence

1. Consolidate tokens and foundational component styles.
2. Add shared layout primitives and migrate the app shell and dashboard reference surfaces.
3. Migrate high-traffic workspace pages: sales, purchases, banking, customers, suppliers, and reports.
4. Migrate accounting, administration, settings, and create/edit flows.
5. Apply the public auth shell to all unauthenticated and utility routes.
6. Run a complete visual and responsive pass, correcting deviations found through the shared patterns.

## Validation

- Build the Vite app and run lint where the existing codebase permits.
- Inspect representative dashboard, list, form, report, auth, loading, error, and empty states at desktop and mobile widths.
- Run the Impeccable detector on changed UI files after implementation.
- Confirm no route loses a workflow, route, permission check, or data connection.

## Out of scope

- Product feature changes, backend changes, data migrations, permissions changes, and a brand rework.
- New marketing pages or visual effects unrelated to task completion.
