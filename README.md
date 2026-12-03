# KanuniLabs — pivot table and data grid for React and plain JavaScript

A **free pivot table** and **data grid** for React and plain JavaScript that stay
responsive at a million rows. Sorting, filtering and aggregation run in a Web
Worker, so the page does not freeze. The free (Community) edition needs **no
licence key** and **may be used commercially**.

```bash
npm i @kanunilabs/pivotgrid-react     # pivot table, React
npm i @kanunilabs/datagrid-react      # data grid, React
npm i @kanunilabs/pivotgrid           # pivot table, plain JavaScript
npm i @kanunilabs/datagrid            # data grid, plain JavaScript
```

<p align="center">
  <a href="https://youtu.be/eRBs3q8dJAM"><img src="media/pivotgrid-poster.webp" width="49%" alt="PivotGrid tour: a pivot table over one million shipment rows with a value filter open. Click to watch the video on YouTube." /></a>
  <a href="https://youtu.be/z9o881bj7MQ"><img src="media/datagrid-poster.webp" width="49%" alt="DataGrid tour: a shipment lines screen with grouping and totals. Click to watch the video on YouTube." /></a>
</p>

<p align="center">
  <sub>Click a picture to watch the tour on YouTube (<a href="https://youtu.be/eRBs3q8dJAM">PivotGrid</a>, 5:35 · <a href="https://youtu.be/z9o881bj7MQ">DataGrid</a>, 3:34). Then try the same screens yourself: <a href="https://www.kanunilabs.com/demos/shipment-price-summary">PivotGrid</a> · <a href="https://www.kanunilabs.com/demos/shipment-lines">DataGrid</a>, no signup, no install.</sub>
</p>

- **Docs** — <https://www.kanunilabs.com/docs>
- **Live demos** — <https://www.kanunilabs.com/demos> · **Playground** — <https://www.kanunilabs.com/playground>
- **Pricing** — <https://www.kanunilabs.com/pricing>
- **Changelog** — [CHANGELOG.md](CHANGELOG.md) · also at <https://www.kanunilabs.com/changelog>
- **Try it in your browser** — [a React pivot on a million rows](https://github.com/kanunilabsdev/pivotgrid-react-example), opens in StackBlitz with one click
- **AI coding assistants** — an [MCP server](MCP.md) that gives Claude Code, Cursor, VS Code and others the docs and the API reference

The tours below run the Enterprise build. Features marked (Enterprise) need a
paid package; the [docs](https://www.kanunilabs.com/docs) say what the free
edition includes.

## PivotGrid in motion

Short clips from the PivotGrid tour, a pivot over 1,000,000 shipment rows.

<table>
  <tr>
    <td width="50%"><img src="media/pivotgrid-drag-field.webp" alt="Dragging the Contract Type field out of the Columns area; the pivot regroups" /><br /><sub><b>Drag a field.</b> Move a field between areas; the Web Worker recomputes the pivot.</sub></td>
    <td width="50%"><img src="media/pivotgrid-value-filter.webp" alt="Filtering the Region field with a checklist of values" /><br /><sub><b>Filter by value.</b> A searchable value list on a field.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/pivotgrid-date-grouping.webp" alt="Grouping a date field by year and then by quarter in Field Settings" /><br /><sub><b>Group dates.</b> Field Settings: year, quarter, month, week or day.</sub></td>
    <td width="50%"><img src="media/pivotgrid-select-cells.webp" alt="Selecting cells in the pivot; the status bar shows their count, sum, average, minimum and maximum" /><br /><sub><b>Select cells.</b> The status bar sums, counts and averages the selection.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/pivotgrid-calculated-measure.webp" alt="The Calculated Measure Designer dialog, building a measure from fields" /><br /><sub><b>Calculated measures.</b> Build a measure from fields in a dialog (Enterprise).</sub></td>
    <td width="50%"><img src="media/pivotgrid-status-bar.webp" alt="A pivot table with selected cells and the status bar below it" /><br /><sub>Still: a selection and the status bar.</sub></td>
  </tr>
</table>

## DataGrid in motion

Short clips from the "Shipment Lines" screen.

<table>
  <tr>
    <td width="50%"><img src="media/datagrid-group-by.webp" alt="Grouping the grid by Shipment from a column menu; group rows show totals" /><br /><sub><b>Group by a column.</b> From the column menu; group rows carry totals (per-group totals are Enterprise).</sub></td>
    <td width="50%"><img src="media/datagrid-nested-groups.webp" alt="Dragging a second column into the group bar to add a nested group level" /><br /><sub><b>Nested groups.</b> Drag a column into the group bar (Enterprise).</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="media/datagrid-charts.webp" alt="The chart panel switching a chart of the grid's own data between column, line, pie and other types" /><br /><sub><b>Chart the grid's data.</b> Switch chart types on the selected range (Enterprise).</sub></td>
    <td width="50%"><img src="media/datagrid-editing.webp" alt="Editing a document's lines: a lookup list fills a new row and the footer totals update" /><br /><sub><b>Edit with totals.</b> Lookup editors, new rows, footer totals.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="media/datagrid-chart-panel.webp" width="49%" alt="The chart panel showing a column chart of net amount and shipped count by customer" />
  <img src="media/datagrid-document-editing.webp" width="49%" alt="The Shipment Document tab with an editable lines grid and totals" />
</p>

## Quick start

React pivot table:

```tsx
import { BasePivotGrid, type PivotField } from '@kanunilabs/pivotgrid-react';
import '@kanunilabs/pivotgrid-react/styles.css';

const fields: PivotField<Row>[] = [
  { id: 'region', dataField: 'region', caption: 'Region', dataType: 'string', area: 'row' },
  { id: 'shipMonth', dataField: 'shipMonth', caption: 'Ship Month', dataType: 'string', area: 'column' },
  { id: 'amountNet', dataField: 'amountNet', caption: 'Net Amount', dataType: 'number', area: 'data', summaryType: 'sum' },
];

<BasePivotGrid gridId="shipments" data={rows} initialFields={fields} />;
```

React data grid:

```tsx
import { DataGrid, type ReactGridColumnDef } from '@kanunilabs/datagrid-react';
import '@kanunilabs/datagrid-react/styles.css';

type Shipment = { id: number; itemName: string; amountNet: number };

const columns: ReactGridColumnDef<Shipment>[] = [
  { field: 'id', headerName: 'ID', dataType: 'number', width: 80 },
  { field: 'itemName', headerName: 'Item name' },
  { field: 'amountNet', headerName: 'Net amount', dataType: 'number' },
];

<DataGrid gridId="shipments" dataSource={rows} rowKey="id" columns={columns} style={{ height: 600 }} />;
```

`rowKey` is required and the data grid needs a height. Plain JavaScript
(`createPivotGrid()`, `createGrid()`), Next.js, the Content-Security-Policy and
every option are in the [docs](https://www.kanunilabs.com/docs).

## AI coding assistants (MCP server)

`@kanunilabs/mcp` is an [MCP](https://modelcontextprotocol.io) server that runs
on your machine and gives an AI coding assistant the DataGrid and PivotGrid
documentation and API reference, so the code it writes uses props that exist.
The docs ship inside the package; the server makes no network requests.

```bash
claude mcp add kanunilabs -- npx -y @kanunilabs/mcp
```

Setup for Claude Code, Claude Desktop, Cursor, VS Code, Windsurf and others,
every tool, versions and troubleshooting: **[MCP.md](MCP.md)**.

## What this repository is

A place to **report bugs and request features**, and to follow releases.

**There is no source code here, and there will not be.** KanuniLabs components
are commercial and closed-source; the packages you install from npm are built
from a private repository. If you are looking for the implementation, it is not
public — that is deliberate, not an oversight.

What you get here instead: a public issue tracker you do not need an account on
our site to use, and release notes you can watch.

## Packages

| Package | Registry | Edition |
| --- | --- | --- |
| [`@kanunilabs/pivotgrid-core`](https://www.npmjs.com/package/@kanunilabs/pivotgrid-core) | public npm | Community |
| [`@kanunilabs/pivotgrid-react`](https://www.npmjs.com/package/@kanunilabs/pivotgrid-react) | public npm | Community |
| `@kanunilabs/pivotgrid-react-enterprise` | private registry | Enterprise |
| [`@kanunilabs/pivotgrid`](https://www.npmjs.com/package/@kanunilabs/pivotgrid) | public npm | Community |
| `@kanunilabs/pivotgrid-enterprise` | private registry | Enterprise |
| [`@kanunilabs/datagrid-core`](https://www.npmjs.com/package/@kanunilabs/datagrid-core) | public npm | Community |
| [`@kanunilabs/datagrid-react`](https://www.npmjs.com/package/@kanunilabs/datagrid-react) | public npm | Community |
| `@kanunilabs/datagrid-react-enterprise` | private registry | Enterprise |
| [`@kanunilabs/datagrid`](https://www.npmjs.com/package/@kanunilabs/datagrid) | public npm | Community |
| `@kanunilabs/datagrid-enterprise` | private registry | Enterprise |
| [`@kanunilabs/mcp`](https://www.npmjs.com/package/@kanunilabs/mcp) | public npm | Docs server for AI assistants, see [MCP.md](MCP.md) |

The Community packages are free and need no licence key. Enterprise packages
ship from a private registry with per-customer credentials — see
[the registry guide](https://www.kanunilabs.com/docs/datagrid/registry).

## Where to take what

|  | Where |
| --- | --- |
| Bug in a component | [Open an issue](../../issues/new/choose) |
| Feature request | [Open an issue](../../issues/new/choose) |
| Problem with the MCP server | [Open an issue](../../issues/new/choose), with what [MCP.md](MCP.md#reporting-a-problem) lists |
| Question about the API | [Docs](https://www.kanunilabs.com/docs), then an issue if the docs are unclear |
| **Licence key, invoice, seats, account** | [Your dashboard](https://www.kanunilabs.com/dashboard) or [contact us](https://www.kanunilabs.com/contact) — **not** a public issue |
| **Security vulnerability** | [SECURITY.md](SECURITY.md) — private disclosure, never a public issue |

> [!WARNING]
> Issues here are **public and permanently indexed**. Never paste a licence
> key, a `.npmrc`, registry credentials, an invoice, or customer data into one.
> If you already did: rotate the credential from your dashboard, then edit or
> delete the issue.

See [SUPPORT.md](SUPPORT.md) for what response to expect on which plan.

## Reporting a good bug

The fastest fixes come from reports that let us reproduce the problem without
guessing. Please include:

- the package **name and version** (`@kanunilabs/datagrid-react@1.0.1`, not "latest");
- React version, bundler (Vite / webpack / Next.js), and browser;
- what you expected versus what happened;
- a **minimal reproduction** — a StackBlitz or CodeSandbox beats a description.
  Community packages install from public npm, so a reproduction needs no licence.

Enterprise-only behaviour cannot be reproduced in a public sandbox. Describe the
configuration instead, and we will reproduce it here.

---

© KanuniLabs. The components are commercial software; see
[Terms](https://www.kanunilabs.com/terms).
