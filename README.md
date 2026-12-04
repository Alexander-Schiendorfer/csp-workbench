# csp-workbench
Toy implementation of constraint programming for lectures.

## Web version (current)

[`web/index.html`](web/index.html) is a single, self-contained HTML file with no dependencies and no build step. Open it locally in a browser, or online at **https://alexander-schiendorfer.github.io/csp-workbench/**. That copy is deployed from `web/` by [`.github/workflows/pages.yml`](.github/workflows/pages.yml) on every push to `master`.

- **Problems:** map colouring of the USA (50 states) and Europe (47 countries), Australia, random geometric graph colouring, N-Queens, Sudoku.
- **Backtracking:**
  - variable ordering: static, degree, MRV, MRV + degree
  - value ordering: input order, random, LCV
  - inference: none, forward checking, MAC (AC-3)
- **Local search:** min-conflicts, with random-walk noise and restarts.
- **Statistics:** assignments, backtracks, constraint checks, values pruned, arc revisions, wipe-outs, dead ends, time.
- **Compare tab:** runs a ladder of configurations over several seeds and charts the medians. For example, unguided backtracking on the USA vs. FC + MRV.
- **Shareable presets via the URL hash:** for example `index.html#problem=usa&varOrder=mrv&inference=fc&run`, or `#problem=europe&tab=compare&compare`.

The *About* tab lists the bugs of the Java version that the rewrite fixes.

## Java version (legacy)

The original Swing/applet implementation lives in `src/` (NetBeans project, `ConstraintSatisfaction.jar`).
