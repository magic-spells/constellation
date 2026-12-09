---
name: v1.3.0 — the viewer on puzzle 0.11, four appearance styles
status: building
version: 1.3.0
connections:
  - RELEASE-V1-2-0
  - STYLE-COLORS
notes:
  - kind: state
    text: >-
      Viewer moved to Puzzle 0.10 (https://github.com/magic-spells/constellation/pull/49, merged
      into release/1.2.0 after v1.2.0 was tagged). Codemod renames: setData → setState, data({
      params, props }), router <Outlet/>, component <Children/>. setState re-runs data() for keys it
      read (D23), so most refresh() calls and the AtlasView setLens workaround are gone; refresh()
      stays where the next keystroke needs the new model. Production builds hash their names
      (app-<hash>.js, styles-<hash>.css). viewer/dist 732.6 → 724.9 KB gzip.
---

Theme: the viewer moves to Puzzle 0.11 and puzzle-pieces 0.11 (the 0.10 move was merged after 1.2.0 was tagged, so it ships here too). Appearance gains the pieces' four styles.

## Upgrade notes

Minor. The plan format, CLI and MCP surface are unchanged.

- **Appearance styles are Dark, Dim, Mixed and Light**, plus System ([[STYLE-COLORS]]). Mixed is a light work panel inside a dark frame. 1.2.0's Medium is now called Dim, and a saved Medium choice loads as Dim.
- **The Dim palette is renamed Cool.** A saved Dim palette loads as Cool. Palettes: Observatory (default), Default, Cool, Warm, Void.
- **Observatory light is a step darker** in muted text and the status colours, so they pass AA on both the page and the frame.
- **Buttons follow the pieces 0.11 recipes:** primary is solid ink, destructive is a solid red.
- **Building the viewer needs Node 24+.** The package runtime stays Node >= 22.
