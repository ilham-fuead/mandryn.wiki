# DBQueryi

`Mandryn\db\DBQueryi` executes SQL built by [Query](./Query) (or your own SQL
with named placeholders). Despite the name it is **PDO-based**, not mysqli.

```php
use Mandryn\db\DBQueryi;
use Mandryn\db\Query;
```

## Constructor

```php
$db = new DBQueryi('localhost', 'root', '', 'inventory_db');
```

| Parameter | Meaning |
|---|---|
| `$host` | MySQL/MariaDB host |
| `$username` | Username |
| `$password` | Password |
| `$database_name` | Database |

The DSN is built as `mysql:host={host};dbname={name};port=3306;charset=utf8` —
the port is hardcoded to 3306. `PDO::ERRMODE_EXCEPTION` is enabled.

## Running a `Query`

```php
use Mandryn\db\constant\QueryType;
use Mandryn\db\constant\DataType;

// Build an INSERT in PREPARE_STATEMENT mode
$q = new Query(QueryType::INSERT);
$q->setTable('inventory_items');
$q->setInsertField('sku', 'SKU-20001', DataType::STR);
$q->setInsertField('item_name', 'Demo Widget', DataType::STR);
$q->setInsertField('quantity_on_hand', 25, DataType::INT);

// Prepare + bind, then set values
$db = new DBQueryi('localhost', 'root', '', 'inventory_db');
$db->setQuery($q);
$db->setFieldValue('sku', 'SKU-20001');
$db->setFieldValue('item_name', 'Demo Widget');
$db->setFieldValue('quantity_on_hand', 25);

// Execute
$db->execute();
```

`setQuery()` prepares the statement and binds every `:field` placeholder to an
internal parameter slot; `setFieldValue()` then sets the slot before `execute()`.
`DataType::INT` fields are bound as `PDO::PARAM_INT`, everything else as string.
`setQuery()` results are meant for commands (INSERT/UPDATE/DELETE); to read rows
back, use `setCustomSql()` + `getCustomSqlRecordset()` (below).

## Public API

| Method | Purpose |
|---|---|
| `setQuery(Query $preparedQueryObj)` | Prepare the `Query` and bind its placeholders. |
| `setFieldValue(string $fieldName, mixed $fieldValue)` | Set a bound parameter value. |
| `execute()` | Execute the prepared statement (command semantics); returns the PDO `execute()` status. |
| `setCustomSql(string $sqlWithPlaceholder, array $placeholderNamesValues)` | Prepare arbitrary SQL with named placeholders (`:name`) and bind the given values. |
| `getCustomSqlRecordset()` | Execute the custom SQL and yield rows (assoc). |
| `executeCustomSqlCommand()` | Execute the custom SQL as a command; returns status and records `$affectedRow`. |
| `closeConnection()` | Release the PDO handle. |

## Custom SQL

`Query` does not cover every statement. For anything else, `setCustomSql()` takes
raw SQL with named placeholders plus a value array:

```php
$db->setCustomSql(
    'SELECT sku, item_name FROM inventory_items WHERE category_id = :cat ORDER BY item_id',
    [':cat' => 2]
);

foreach ($db->getCustomSqlRecordset() as $row) {
    echo $row['sku'], ' - ', $row['item_name'], "\n";
}
```

## Caveats

- **Port 3306 is hardcoded** in the DSN.
- **PDO errors are printed to stdout** — never use `DBQueryi` where stdout is a
  protocol channel (e.g. the MCP server, which uses `MysqliDbConnection`
  instead).
- For raw mysqli access and recordset helpers (`fetchRow`, `getRowsInJSON`),
  see the legacy [DBQuery](./DBQuery) page.

The MCP layer's database tooling is documented at [MCP Server](./MCP-Server);
the builder this class executes is [Query](./Query).
