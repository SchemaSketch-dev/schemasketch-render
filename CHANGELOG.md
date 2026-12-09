# Changelog

`schemasketch-render`, the SchemaSketch SVG renderer. Versions follow
[Semantic Versioning](https://semver.org).

## 1.0.7 (2026-12-09)

- Newer DBML syntax no longer breaks a drawing. An optional relationship
  (`Ref: posts.user_id >? users.id`, `?` on either side) used to keep the `?` in the
  table name, so its line was missing; it now draws. A `checks { }` or `records { }`
  block inside a table used to be drawn as fake columns; it is now left out.
- Includes the 1.0.6 README change, which was never published to npm.

## 1.0.6 (2026-11-24)

- README shows a live example diagram, drawn by this renderer through a SchemaSketch share
  link. No changes to the output.

## 1.0.5 (2026-11-17)

- `TablePartial` support: shared columns, indexes and settings injected into tables with
  `~name`, following the DBML rules (the table's own definitions win; between partials, the
  last injected wins). An unknown partial, or a partial that injects another, is reported as
  an error. Before, partials were ignored without any error.

## 1.0.4 (2026-11-17)

- Composite relationships (`Ref: lines.(order_id, region) > orders.(id, region)`) keep every
  column: refs now have `fromColumns` and `toColumns` arrays. `fromColumn`/`toColumn` stay as
  the first column, so existing code keeps working. The line is drawn from the first column,
  as before.

## 1.0.3 (2026-11-17)

- Fixed: named relationships (`Ref fk_orders_customer: orders.customer_id > customers.id`,
  quoted names, and `Ref name { ... }` blocks) were dropped, so their lines weren't drawn.
  A named `Ref` line followed by a table also swallowed that table. Refs now keep their
  name (`ref.name`).

## 1.0.2 (2026-11-17)

- Fixed: relationships between schema-qualified tables (`public.users`,
  `billing.invoices`) weren't drawn. Refs lost their schema, so they pointed at a table
  that didn't exist. They now keep it, and `public` counts as the default schema, so
  `users` and `public.users` are the same table.

## 1.0.1 (2026-11-17)

- The public repository now runs the full test suite: the renderer's own tests (with the
  sample schemas they draw) and new parser tests, on Node 18, 22 and 24. They ship on
  GitHub, not in the npm package.
- README badges: version, tests, downloads, Node, dependencies, license, service status.
- No change to the rendered output.

## 1.0.0 (2026-11-17)

- First release: `renderSvg`, `renderSvgFromDbml`, `layout`, `measureTable`, `esc` and
  `RENDERER_VERSION`. Draws tables, relationships and table groups as a standalone SVG,
  in light, dark or automatic colours.
