# Mandryn Component Library

**Matured & Agile Norms and DRY Approach Indefinitely (n<sup>th</sup>)** — a PHP component
library for database access, recordset paging, request input handling, and form controls.

[![tests](https://github.com/ilham-fuead/mandryn/actions/workflows/tests.yml/badge.svg)](https://github.com/ilham-fuead/mandryn/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/ilham-fuead/mandryn/blob/master/LICENSE)
[![php](https://img.shields.io/badge/php-%3E%3D8.3.6-777bb4.svg)](https://github.com/ilham-fuead/mandryn/blob/master/composer.json)

## Requirements

- PHP **8.3.6** or newer, with the `mysqli` and `mysqlnd` extensions
- MySQL or MariaDB for the database and paging components

## Installation

```bash
composer require mandryn/mandryn dev-master
```

## What's inside

### Namespaced core (`src/db`, `src/http`)

| Namespace | Classes | Purpose |
|---|---|---|
| `Mandryn\db` | `Query`, `DBQueryi` | SQL string building and PDO-backed prepared-statement execution |
| `Mandryn\db\constant` | `QueryType`, `SqlStringType`, `DataType`, `ConditionType`, `AppenderOperator`, `EngineType` | Type-safe constants for the query builders |
| `Mandryn\http` | `ConcurrentRequest`, `HttpUrl` | Parallel HTTP requests and URL helpers |

### Global namespace — legacy (`src/mandryn_v1`)

| Classes | Purpose |
|---|---|
| `DBQuery`, `DBCommand`, `SQLQuery`, `DBQueryEZ`, `SQLQueryES` | Older-generation database convenience wrappers |
| `UniversalPaging`, `PagingInfo`, `IPagingType`, `Pagination`, `Sorting`, `Searching` | Recordset paging and list controls |
| `MagicInput`, `MagicObject`, `Field`, `FilterDefinition`, `TextLiteral`, `Utilities` | Request input, validation, and array/object helpers |
| `Login`, `User` | Authentication and user loading |
| `Checkbox`, `Radio`, `RadioCheckBox`, `Select` | HTML form controls |

Classes under `src/mandryn_v1/` are autoloaded into the **global namespace** (the historical
convention this library ships with); everything under `src/db/` and `src/http/` is namespaced.

## Wiki pages

- **[UniversalPaging](./UniversalPaging)** — recordset paging: `AUTO_VIRTUAL`, `MANUAL`, blind mode, memory tables
- **[DBQuery](./DBQuery)** — mysqli connection and recordset wrapper
- **[DBCommand](./DBCommand)** — INSERT/UPDATE command builder
- **[Transaction example](./Example)** — multi-statement transactions with `DBCommand`
- **[MagicInput](./MagicInput-v1.4.2)** — input definition, validation, and sanitization
- **[MagicInput example](./MagicInput)** — JSON request → SQL update walkthrough
- **Constants** — [IFieldType](./IFieldType) · [IComparisonType](./IComparisonType) · [IConditionOperator](./IConditionOperator) · [IColumnSortOrder](./IColumnSortOrder) · [IWildcardPosition](./IWildcardPosition)
- **Examples** — runnable `inventory_db` demos in [`examples/inventory`](https://github.com/ilham-fuead/mandryn/tree/master/examples/inventory), with the [DB generation](https://github.com/ilham-fuead/mandryn/blob/master/sql/inventory_db_generate.sql) and [seeding](https://github.com/ilham-fuead/mandryn/blob/master/sql/inventory_db_seed.sql) scripts

## Repository

Source, issues, and in-repo docs: <https://github.com/ilham-fuead/mandryn>

## Support

For enterprise training, consultation, or project proposals:

- e-mail: <ilham.fuead@gmail.com>
- mobile: 60133820757
