# Query

`Mandryn\db\Query` is the modern SQL string builder. It covers CREATE / SELECT /
INSERT / UPDATE / DELETE and can emit the statement in two forms:

- **`SQL_STRING`** (default) — values interpolated and escaped inline (requires a value escaper for string values)
- **`PREPARE_STATEMENT`** — values become named `:field` placeholders, ready for `DBQueryi`

```php
use Mandryn\db\Query;
use Mandryn\db\DBQueryi;
use Mandryn\db\constant\QueryType;
use Mandryn\db\constant\DataType;
use Mandryn\db\constant\ConditionType;
use Mandryn\db\constant\AppenderOperator;
use Mandryn\db\constant\SqlStringType;
```

## Building a query

```php
// SELECT
$q = new Query(QueryType::SELECT);
$q->setTable('inventory_items');
$q->setSelectField('sku', 'item_name', 'status');
$q->setConditionField('status', ConditionType::EQUAL, 'LOW_STOCK', DataType::STR, AppenderOperator::NONE_OPR);
$q->setConditionField('quantity_on_hand', ConditionType::LESS_THAN, 10, DataType::INT, AppenderOperator::AND_OPR);

$sql = $q->getQueryString(SqlStringType::PREPARE_STATEMENT);
// SELECT sku,item_name,status FROM inventory_items WHERE status = :status AND quantity_on_hand < :quantity_on_hand
```

## Public API

| Method | Purpose |
|---|---|
| `__construct(string $QueryType)` | Choose `QueryType::{CREATE,SELECT,INSERT,UPDATE,DELETE}`. |
| `setTable(mixed $tableName)` | Set the table; validated as a plain identifier (optionally backtick-quoted or `table.column`). |
| `setSelectField(string $fieldName, string ...$moreFields)` | Add one or more select fields/expressions. |
| `setInsertField(string $fieldName, mixed $value, int $DataType)` | Add an INSERT column (repeat per column). |
| `setUpdateField(string $fieldName, mixed $value, int $DataType)` | Add a SET column for UPDATE. |
| `setConditionField(string $fieldName, string $ConditionType, mixed $value, int $DataType, string $AppenderOperator)` | Add a WHERE condition. |
| `setCreateTableEngineType(string $EngineType)` | Engine for CREATE (`EngineType::*`). |
| `setCreateTableStructureSQL(string $sql)` | Column/constraint SQL body for CREATE. |
| `setValueEscaper(callable $escaper)` / `hasValueEscaper()` | Escape routine used by `SQL_STRING` mode. |
| `allowUnscopedWrite(bool $allow = true)` | Opt in to UPDATE/DELETE without WHERE. |
| `getQueryString(int $SqlStringType = SQL_STRING)` | Emit the final SQL. |

## Output modes

- **`SqlStringType::SQL_STRING`** — values are written inline. `DataType::INT`
  values are strictly validated as integers; other types must pass through a
  value escaper or the builder **refuses to emit the SQL**:
  `$query->setValueEscaper([$dbQuery, 'escape_string'])` (use the escape
  routine of the connection that will run the query).
- **`SqlStringType::PREPARE_STATEMENT`** — string/non-INT values become named
  `:field` placeholders. No escaper needed; bind values via `DBQueryi`.

## Safety guards

- **Unscoped writes refused.** UPDATE or DELETE with no condition throws a
  `RuntimeException` unless `allowUnscopedWrite(true)` was called.
- **Identifiers validated.** Table/column names must be plain identifiers;
  select fields and condition fields may be expressions but semicolons, quotes,
  comment markers and control characters are rejected.
- **INTs stay ints.** A `DataType::INT` field only accepts integers, integer
  strings (`-?\d+`), or bools — never arbitrary SQL.

## Constants

| Class | Constants |
|---|---|
| `QueryType` | `CREATE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| `SqlStringType` | `SQL_STRING` (1), `PREPARE_STATEMENT` (2) |
| `DataType` | `NULL` (0), `INT` (1), `STR` (2), `LOB` (3) |
| `ConditionType` | `EQUAL`, `NOT_EQUAL`, `GREATER_THAN`, `GREATER_THAN_OR_EQUAL`, `LESS_THAN`, `LESS_THAN_OR_EQUAL`, `IS_NULL`, `IS_NOT_NULL`, `LIKE` |
| `AppenderOperator` | `NONE_OPR` (`NONE`), `AND_OPR` (`AND`), `OR_OPR` (`OR`) |
| `EngineType` | `MyISAM`, `InnoDB`, `BerkeleyDB`, `BLACKHOLE`, `MEMORY` |

## Worked example

```php
use Mandryn\db\Query;
use Mandryn\db\DBQueryi;
use Mandryn\db\constant\QueryType;
use Mandryn\db\constant\DataType;
use Mandryn\db\constant\ConditionType;
use Mandryn\db\constant\AppenderOperator;
use Mandryn\db\constant\SqlStringType;

// UPDATE inventory_items SET quantity_on_hand = :quantity_on_hand WHERE sku = :sku
$q = new Query(QueryType::UPDATE);
$q->setTable('inventory_items');
$q->setUpdateField('quantity_on_hand', 88, DataType::INT);
$q->setConditionField('sku', ConditionType::EQUAL, 'SKU-00001', DataType::STR, AppenderOperator::NONE_OPR);

$db = new DBQueryi('localhost', 'root', '', 'inventory_db');
$db->setQuery($q);
$db->setFieldValue('sku', 'SKU-00001');
$db->setFieldValue('quantity_on_hand', 88);
$db->execute();
```

Execution is handled by [DBQueryi](./DBQueryi); the MCP layer also builds on
`Query` for its SQL tooling (see [MCP Server](./MCP-Server)).
