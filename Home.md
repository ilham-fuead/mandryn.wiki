# Mandryn Component Library

**Matured & Agile Norms and DRY Approach Indefinitely (n<sup>th</sup>)** — a PHP
component library for database access, recordset paging, request input handling,
form controls, and an MCP stdio server for AI agents. Current release: **6.0.2**.

[![tests](https://github.com/ilham-fuead/mandryn/actions/workflows/tests.yml/badge.svg)](https://github.com/ilham-fuead/mandryn/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/ilham-fuead/mandryn/blob/master/LICENSE)
[![php](https://img.shields.io/badge/php-%3E%3D8.3.6-777bb4.svg)](https://github.com/ilham-fuead/mandryn/blob/master/composer.json)

## Requirements

- PHP **8.3.6** or newer, with the `mysqli` and `mysqlnd` extensions
- MySQL or MariaDB for the database and paging components
- `guzzlehttp/guzzle` (pulled in by Composer)

## Installation

```bash
composer require mandryn/mandryn:^6.0
```

## What's inside

### Modern namespaced core

| Namespace | Classes | Purpose |
|---|---|---|
| `Mandryn\db` | `Query`, `DBQueryi` | SQL string builder + PDO-backed executor (prepared statements) |
| `Mandryn\db\constant` | `QueryType`, `SqlStringType`, `DataType`, `ConditionType`, `AppenderOperator`, `EngineType` | Type-safe constants for the query builder |
| `Mandryn\http` | `ConcurrentRequest`, `HttpUrl`, `MagicInput` | Parallel HTTP requests, URL helpers, and validated input objects |
| `Mandryn\db` | `Query`, `DBQueryi`, `MagicObject` | SQL string builder, PDO executor, and dynamic row objects |
| `Mandryn\Mcp` | `Server`, `ToolRegistry`, `SqlGuard`, `Tools\*`, `Connection\*` | MCP stdio server exposing DB/paging/fetch as agent tools |

### Legacy layer — global namespace (`src/mandryn_v1/`)

| Classes | Purpose |
|---|---|
| `DBQuery`, `DBCommand`, `SQLQuery`, `DBQueryEZ`, `SQLQueryES` | Older-generation database convenience wrappers |
| `UniversalPaging`, `PagingInfo`, `IPagingType`, `Pagination`, `Sorting`, `Searching` | Recordset paging and list controls |
| `MagicInput`, `MagicObject`, `Field`, `FilterDefinition`, `TextLiteral`, `Utilities` | Request input, validation, and array/object helpers |
| `Login`, `User` | Authentication and user loading |
| `Checkbox`, `Radio`, `RadioCheckBox`, `Select` | HTML form controls |

Legacy classes autoload into the **global namespace** (the historical convention
this library ships with); all new code is namespaced under `Mandryn\*`.

## MCP server (for AI agents)

`bin/mandryn-mcp` exposes four tools over stdio (JSON-RPC 2.0): `mandryn_schema`,
`mandryn_query`, `mandryn_page`, and `mandryn_fetch`. Read-only by default; write
statements require `--allow-writes`. Full guide: **[MCP Server](./MCP-Server)**.

## Wiki pages

- **[MCP Server](./MCP-Server)** — running and connecting the `mandryn-mcp` server
- **Modern database** — [Query](./Query) · [DBQueryi](./DBQueryi) · [MagicObject](./MagicObject) · [MagicInput (modern)](./MagicInput-Modern)
- **[UniversalPaging](./UniversalPaging)** — `AUTO_VIRTUAL`, `MANUAL`, blind mode, memory tables
- **Legacy database** — [DBQuery](./DBQuery) · [DBCommand](./DBCommand) · [Transaction example](./Example)
- **Legacy input** — [MagicInput](./MagicInput-v1.4.2) · [MagicInput example](./MagicInput)
- **Legacy constants** — [IFieldType](./IFieldType) · [IComparisonType](./IComparisonType) · [IConditionOperator](./IConditionOperator) · [IColumnSortOrder](./IColumnSortOrder) · [IWildcardPosition](./IWildcardPosition)
- **Examples** — runnable `inventory_db` demos in [`examples/inventory`](https://github.com/ilham-fuead/mandryn/tree/master/examples/inventory), with the [DB generation](https://github.com/ilham-fuead/mandryn/blob/master/sql/inventory_db_generate.sql) and [seeding](https://github.com/ilham-fuead/mandryn/blob/master/sql/inventory_db_seed.sql) scripts

## Repository

Source, issues, and in-repo docs: <https://github.com/ilham-fuead/mandryn>

## Support

For enterprise training, consultation, or project proposals:

- e-mail: <ilham.fuead@gmail.com>
- mobile: 60133820757
