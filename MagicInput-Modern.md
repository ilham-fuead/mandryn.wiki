# MagicInput (modern)

> Modern namespaced core -- `Mandryn\http\MagicInput`. See [Home](./Home) for the
> layer overview. The legacy global-namespace version lives in `src/mandryn_v1/`
> and is documented on [MagicInput (legacy)](./MagicInput-v1.4.2).

A modern, decoupled input validator. It validates GET/POST/JSON/header
inputs against a definition list, removes undefined keys, and extends
`MagicObject` so validated data can be serialised, renamed and consumed
like any other row object. It is decoupled from superglobals and database
connections, so it can be unit-tested and reused in any SAPI.

## Quick start

```php
use Mandryn\http\MagicInput;

$input = new MagicInput($_POST);
$input->setInputsDefinition([
    ["id", "i", true],
    ["name", "s", true],
    ["email", "e", true],
    ["age", "i", false],
]);

if ($input->isInputsComplied()) {
    $data = $input->toArray();
    // $data contains only defined, validated keys
}
```

## Integration with Query and DBQueryi

Since `MagicInput` extends `MagicObject`, validated input can feed directly
into `Query` builders and be hydrated from `DBQueryi` results:

```php
use Mandryn\db\Query;
use Mandryn\db\DBQueryi;
use Mandryn\db\MagicObject;
use Mandryn\http\MagicInput;
use Mandryn\db\constant\QueryType;
use Mandryn\db\constant\SqlStringType;
use Mandryn\db\constant\DataType;

// 1. Validate input
$input = new MagicInput($_POST);
$input->setInputsDefinition([
    ["name", "s", true],
    ["email", "e", true],
]);

if (!$input->isInputsComplied()) {
    // handle validation errors
    $errors = $input->getNonCompliedInputList();
    return;
}

// 2. Build INSERT via Query
$q = new Query(QueryType::INSERT);
$q->setTable("users");
$q->setInsertField("name", $input->name, DataType::STR);
$q->setInsertField("email", $input->email, DataType::STR);
$sql = $q->getQueryString(SqlStringType::PREPARE_STATEMENT);

// 3. Execute via DBQueryi
$db = new DBQueryi("localhost", "user", "pass", "mydb");
$db->setCustomSql($sql, [":name" => $input->name, ":email" => $input->email]);
$db->executeCustomSqlCommand();

// 4. Hydrate result back into a MagicObject
$db->setCustomSql("SELECT * FROM users WHERE email = :e", [":e" => $input->email]);
foreach ($db->getCustomSqlObjects() as $row) {
    echo $row->id, " ", $row->name, "\n";
}
```

## API

| Method | Purpose |
|---|---|
| `setInputsDefinition(array $defs, bool $removeNonDefineInput = true)` | Define acceptable inputs and their types |
| `isInputsComplied()` | Returns true if all inputs pass validation |
| `getNonCompliedInputList()` | List of non-compliant inputs with error messages |
| `getInputsDefinition()` | Return the defined input schema |
| `applyInputDefinition()` | Run validation (called automatically by `isInputsComplied`) |
| `toArray()` / `getJsonString()` | Return validated data (inherited from `MagicObject`) |

## Type codes

| Code | Meaning |
|---|---|
| `i` | Integer |
| `f` | Float |
| `n` | Numeric (integer or float) |
| `d` | Date (`Y-m-d`) |
| `dt` | Datetime (`Y-m-d H:i:s`) |
| `e` | Email |
| `h` / `hs` | Request header (sanitised) |
| `s` / `u` | String / unknown |

## Notes

- Decoupled from `$_GET`/`$_POST`/superglobals: pass data via constructor.
- No database connection required for validation -- sanitisation for DB
  is the caller responsibility (use prepared statements via `DBQueryi`).
- Extends `MagicObject`, so validated input serialises, renames, and
  hydrates like any other row object.

## See also

- [MagicObject (modern)](./MagicObject) -- dynamic row objects
- [Query](./Query) -- SQL string builder
- [DBQueryi](./DBQueryi) -- PDO-backed executor
- [MagicInput (legacy)](./MagicInput-v1.4.2) -- legacy global-namespace version