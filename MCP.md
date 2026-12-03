# KanuniLabs MCP server (`@kanunilabs/mcp`)

The KanuniLabs DataGrid and PivotGrid documentation and API reference, for AI
coding assistants. It is an [MCP](https://modelcontextprotocol.io) server that
runs on your machine and talks to your assistant over stdio.

An assistant that writes grid code from memory guesses prop names, and a prop
that does not exist does nothing: no error, no effect. With this server
connected, the assistant looks the names up instead.

This page was written against `@kanunilabs/mcp` 1.0.42. Where something here
and the package disagree, the package is right: run
`npx -y @kanunilabs/mcp --help`, and tell us in an issue.

**Contents:** [What it is](#what-it-is-and-what-it-is-not) ·
[Requirements](#requirements) · [Set up your client](#set-up-your-client) ·
[Tools](#tools) · [Resources and prompts](#resources-and-prompts) ·
[The skill](#the-skill) · [Versions](#versions-and-updating) ·
[Troubleshooting](#troubleshooting) · [Privacy](#privacy) ·
[Reporting a problem](#reporting-a-problem)

## What it is, and what it is not

- **A local server.** Your assistant starts it as a child process
  (`npx -y @kanunilabs/mcp`) and talks to it over stdio. There is no remote or
  hosted endpoint and none is planned: the package is the only way to use it.
- **The docs are inside the package.** The guides, the generated API reference
  and the release notes ship in the package as one data file. The server reads
  that file and nothing else.
- **It makes no network requests.** The server code has no HTTP client, and the
  built bundle contains none. (`npx` itself downloads the package from npm the
  first time it runs; that is `npx`, not the server.)
- **It does not run or call an AI model.** It looks things up and returns
  Markdown; the assistant does the writing.
- **It is read-only.** All five tools are marked read-only, non-destructive and
  closed-world (they touch nothing outside the bundled docs). The only command
  that writes a file is `install-skill`, run by you, see [The skill](#the-skill).
- **It covers both products.** DataGrid and PivotGrid, the free packages and
  the Enterprise packages. Enterprise features are described, and marked as
  needing a licence key; the Enterprise packages themselves install from a
  private registry, not public npm.

It does not read your project, your code, your licence key or your data.

## Requirements

- **Node.js 18 or newer** (`engines.node` is `>=18`).
- `npx`, which comes with Node.
- An MCP client that can start a local stdio server.

The server's command is always the same: `npx`, with the arguments
`-y @kanunilabs/mcp`. The package also installs a binary named `kanunilabs-mcp`.

## Set up your client

### Claude Code

```bash
claude mcp add kanunilabs -- npx -y @kanunilabs/mcp
```

On Windows outside WSL, `npx` needs a `cmd /c` in front:

```bash
claude mcp add kanunilabs -- cmd /c npx -y @kanunilabs/mcp
```

### Cursor

Add to `.cursor/mcp.json` in the project, or to `~/.cursor/mcp.json` for every
project:

```json
{
  "mcpServers": {
    "kanunilabs": { "command": "npx", "args": ["-y", "@kanunilabs/mcp"] }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "kanunilabs": { "type": "stdio", "command": "npx", "args": ["-y", "@kanunilabs/mcp"] }
  }
}
```

### Claude Desktop and Windsurf

> These two are **not covered by our own setup guide**, and we have not
> written a tested recipe for them. What follows is the standard MCP client
> configuration; check your client's own documentation for the exact file
> location in your version.

Both read a JSON file with an `mcpServers` object, the same shape as Cursor's:

```json
{
  "mcpServers": {
    "kanunilabs": { "command": "npx", "args": ["-y", "@kanunilabs/mcp"] }
  }
}
```

| Client | Config file (usual location) |
| --- | --- |
| Claude Desktop, Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Claude Desktop, macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |

Restart the client after editing the file. On Windows, if the client cannot
start `npx` directly, use the same fix as for Claude Code:
`"command": "cmd", "args": ["/c", "npx", "-y", "@kanunilabs/mcp"]`.

### Any other assistant

Any MCP client that starts a local (stdio) server works: the command is `npx`
and the arguments are `-y @kanunilabs/mcp`.

### Check that it is connected

Ask the assistant something only the reference knows, such as which members
`DataGridProps` has (or `PivotLayoutState`, for PivotGrid). It should call
`get_api` and answer with a list taken from the reference.

You can also run the package by hand:

```bash
npx -y @kanunilabs/mcp --version    # prints the version, e.g. 1.0.42
npx -y @kanunilabs/mcp --help
```

Run with no arguments, it starts the server and waits silently for an MCP
client on standard input; that is not a hang.

## Tools

Five tools, all read-only. Every answer is Markdown. Answers that return a page
(`get_doc`, `get_api`) begin with a `Source:` line, the URL of the page on
kanunilabs.com, so the assistant can cite it and you can check it; search
results name the page id and `get_changes` ends with a link to the full notes. An answer is cut at 40,000 characters (about
10,000 tokens); a longer page is cut at a heading and the answer says how to
read the rest one section at a time.

Parameters marked **required** must be sent; the others are optional.

### `search_docs`

Full-text search over the guides and the API reference. It splits identifiers
on case, so `showColumnTotals` is found by "column totals", and "hide" also
matches options called `show...`. Returns page ids with the matching section.

| Parameter | Type | | Meaning |
| --- | --- | --- | --- |
| `query` | string, at least 1 character | **required** | What to look for, in words or as an identifier: `"export to excel"`, `"showColumnTotals"` |
| `product` | `"datagrid"` or `"pivotgrid"` | optional | Limit to one product |
| `kind` | `"guide"` or `"api"` | optional | Only guide pages, or only API reference pages |
| `limit` | integer 1 to 20 | optional | How many results (default 8) |

Answer shape:

```text
Results for "column totals". Read one with `get_doc` and its id.

1. **PivotLayoutState** — id `/docs/pivotgrid/api/interfaces/PivotLayoutState`
   PivotGrid API · interface in @kanunilabs/pivotgrid-react (free Community package)
   Member: `PivotLayoutState.showColumnTotals` (read it with `get_api`)
   ...snippet...
   Also in: `/docs/pivotgrid/api/javascript/interfaces/PivotLayoutState` (@kanunilabs/pivotgrid)
```

If nothing matches, it says so and points to `list_docs`.

### `get_doc`

One page as Markdown, whole or one section.

| Parameter | Type | | Meaning |
| --- | --- | --- | --- |
| `id` | string, at least 1 character | **required** | A page id from `search_docs` or `list_docs` (`/docs/pivotgrid/export`), or the page's kanunilabs.com URL. A `#anchor` on the URL selects a section; a trailing `.md` is ignored |
| `section` | string | optional | A heading on the page, e.g. `"Column totals"`, or a member name; returns that heading and what is under it |

If the id does not exist, the answer lists the closest pages. If the section
does not exist, it lists the page's sections.

### `get_api`

The API reference of one exported type, component, class or function by its
exact name (`DataGridProps`, `PivotGridLayout`), or one member of it
(`DataGridProps.columns`). Use it to check that a prop or option exists before
writing it.

| Parameter | Type | | Meaning |
| --- | --- | --- | --- |
| `name` | string, at least 1 character | **required** | `Symbol` or `Symbol.member`. Case does not matter; a trailing `()` is ignored |
| `product` | `"datagrid"` or `"pivotgrid"` | optional | Limit to one product |

Behaviour worth knowing:

- A symbol exported by several packages (the React and the plain JavaScript
  package export the same type) is answered once, followed by
  `Also exported as ... by: ...`.
- A symbol without the member you asked for answers
  `` `Symbol` has no member "x". Its members: ... `` with the real list.
- A bare member name (`columns`) that belongs to one symbol is answered as that
  symbol's member; if several symbols have it, they are listed as
  `Symbol.member` so you can ask again.
- A name that is neither a symbol nor a member lists the closest API pages.

### `list_docs`

The table of contents.

| Parameter | Type | | Meaning |
| --- | --- | --- | --- |
| `product` | `"datagrid"` or `"pivotgrid"` | optional | Limit to one product (default: both) |
| `kind` | `"guide"` or `"api"` | optional | `guide` (default): the guide pages in reading order. `api`: the exported symbols of each package |
| `package` | string | optional | With `kind` `api`: one npm package, e.g. `@kanunilabs/datagrid-react` |

Each product's section starts with its description, its install command and its
packages with their versions and licence (free or commercial).

### `get_changes`

Release notes of a product between two versions, starting with what an
upgrading app must check or change. Without versions: every release.

| Parameter | Type | | Meaning |
| --- | --- | --- | --- |
| `product` | `"datagrid"` or `"pivotgrid"` | **required** | Which product |
| `from` | string | optional | The version the app is on now (**excluded**), e.g. `"1.5.0"` |
| `to` | string | optional | The version to upgrade to (**included**). Default: the newest |
| `upgrade_only` | boolean | optional | Only the "before you upgrade" notes, not the full release notes |

The answer opens with a "Before you upgrade" list (`version: note`), then the
releases newest first. It also reminds the assistant to upgrade every package of
a product together, to the versions of one release.

## Resources and prompts

The server registers **tools only**: no MCP resources and no MCP prompts. It
does send the client a short set of `instructions` when it connects: what the
server covers, the products and the package versions, and the advice to look a
name up with `get_api` or `search_docs` instead of guessing it.

## The skill

Besides the server there is a **skill**: one instruction file
(`SKILL.md`, named `kanunilabs-grids`) that an assistant reads when a task
involves the grids. It tells the assistant which package to pick (free or
Enterprise, React or plain JavaScript), how to install and set up a grid, the
Enterprise licence key, the Web Worker and Content-Security-Policy, Next.js,
export, large data and upgrading, and to use the MCP server when it is
connected (and `llms.txt` / `llms-full.txt` on kanunilabs.com when it is not).

Install it into a project:

```bash
npx -y @kanunilabs/mcp install-skill
```

This writes `.claude/skills/kanunilabs-grids/SKILL.md` in the current folder,
where Claude Code finds skills. For an assistant that reads skills from another
folder, name it:

```bash
npx -y @kanunilabs/mcp install-skill path/to/skills/kanunilabs-grids
```

If a different `SKILL.md` is already there it is **not** overwritten (it may
hold your edits): the command stops with a message. Run it again with `--force`
to replace your copy with the one in the package. If the file is identical it
says it is already up to date.

The skill is optional. The server works without it, and the skill works (with
the web files) without the server.

## Versions and updating

The documentation is **a copy taken when the package was published**. It
describes the package versions the server prints in its `instructions` and in
`list_docs`, not whatever is newest on the website.

- Both products are in one package. Its own version (`--version`) is unrelated
  to the grid packages' versions.
- A package is published with each release of the grids, so a recent
  `@kanunilabs/mcp` describes the latest grid versions.
- If your assistant gives advice that does not match the grid version you have,
  compare it with `list_docs`, and use `get_changes` for the difference.

**Updating.** This part is general `npx` behaviour, not something the server
does: `npx` keeps a downloaded package in its cache and may keep using it. To
be sure you have the newest, pin the tag in your client's configuration
(`npx -y @kanunilabs/mcp@latest`) or clear the cache (delete the `_npx` folder inside the
folder `npm config get cache` prints), then restart the
client.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The client says the server failed to start, or never connects | Run `npx -y @kanunilabs/mcp --version` in a terminal. If that fails, the problem is Node, `npx` or the network, not the server |
| Node is too old | The package needs Node 18 or newer (`node --version`). Upgrade Node, then restart the client |
| Windows: `npx` is not found or the process does not start | Use `cmd /c`: for Claude Code `claude mcp add kanunilabs -- cmd /c npx -y @kanunilabs/mcp`; in a JSON config `"command": "cmd", "args": ["/c", "npx", "-y", "@kanunilabs/mcp"]` |
| Behind a company proxy, the first start hangs | `npx` must download the package from npm once. Set your npm proxy (`npm config set proxy ...`, `https-proxy ...`) or install once where npm is reachable. After that the server itself needs no network |
| An old answer, or tools missing | `npx` may be running a cached older copy. Use `@kanunilabs/mcp@latest` or clear the `npx` cache (see above), then restart the client |
| The client lists no tools after an edit | Restart the client; many only read the MCP configuration at start |
| `kanunilabs-mcp: The documentation bundle ... is missing` | The package is incomplete (the docs file did not install). Clear the `npx` cache and run again; if it persists, report it |
| `kanunilabs-mcp: Unknown documentation bundle format` | The data file is in a format this server version does not know. Clear the `npx` cache; if it persists, report it |
| `install-skill`: "exists and differs from this version's skill" | Your `SKILL.md` was changed; add `--force` to replace it |
| The assistant ignores the server | Ask it to use the `kanunilabs` tools by name ("check `get_api` for `DataGridProps.columns`"), and confirm the server shows as connected in the client |

**Logs.** The server writes nothing to standard output except the MCP protocol.
Its own error messages go to standard error, prefixed `kanunilabs-mcp:`. Where
your client shows a server's stderr or log is client-specific; look for an MCP
or "server logs" view in it.

## Privacy

- The server makes no network requests; the documentation is read from a file
  inside the package.
- It receives only what your assistant sends in a tool call (a search phrase, a
  page id, a symbol name) and answers from the bundled docs. It does not look at
  your files.
- It sends nothing to KanuniLabs. We do not see your searches or your questions.
- Your assistant, and the AI service behind it, do see the answers the tools
  return, as with any tool; what that service does with them is governed by that
  service.
- `npx` contacts the npm registry to download the package; that is npm's
  traffic, not ours.

## Reporting a problem

Open an issue in this repository: **[new issue](../../issues/new/choose)**. The
issue form asks for the component; choose "MCP server (@kanunilabs/mcp)". Please include:

- the **client** (Claude Code, Cursor, VS Code, Claude Desktop, Windsurf, other)
  and its version;
- your **operating system** and, on Windows, whether you use WSL;
- the **Node version** (`node --version`) and the **server version**
  (`npx -y @kanunilabs/mcp --version`);
- the **exact configuration** you used (the command and arguments, or the JSON
  block), with any unrelated secrets removed;
- the **tool call** that went wrong (tool name and arguments) and the answer you
  got, or the **error text** from the client's server log;
- what you expected instead. If the answer was wrong or out of date, the page URL
  from its `Source:` line.

Issues here are public and permanently indexed: never paste a licence key, an
`.npmrc` or registry credentials. For anything tied to your account, use your
[dashboard](https://www.kanunilabs.com/dashboard). The package also lists
`hello@kanunilabs.com` for problems. See [SUPPORT.md](SUPPORT.md) for the
response to expect.

More: the setup guides on the site —
[DataGrid](https://www.kanunilabs.com/docs/datagrid/ai-assistants) and
[PivotGrid](https://www.kanunilabs.com/docs/pivotgrid/ai-assistants) — and the
package page on [npm](https://www.npmjs.com/package/@kanunilabs/mcp).
