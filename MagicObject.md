# MagicObject (modern)

> Modern namespaced core -- Mandryn\db\MagicObject. See [Home](./Home) for the
> layer overview. The legacy global-namespace version lives in src/mandryn_v1/
> and is documented on [MagicInput (legacy)](./MagicInput-v1.4.2).

A lightweight dynamic object: on-the-fly properties backed by a typed array,
with row hydration, column-name mapping and JSON serialisation. Pairs with
Query (build SQL) and DBQueryi (execute + hydrate) so database rows
become objects without an ORM.

## Quick start

```php
use Mandryn\db\MagicObject;
use Mandryn\db\DBQueryi;

$db = new DBQueryi("localhost", "user", "pass", "mydb");
$db->setCustomSql("SELECT id, user_name FROM users WHERE active = :a", [":a" => 1]);

foreach ($db->getCustomSqlObjects(["user_name" => "name"]) as $row) {
    echo $row->id, " ", $row->name, "\n";
    echo $row->getJsonString(), "\n";
}
```

## API

| Method | Purpose |
|---|---|
| fromArray(array $data, array $columnMap = []) | Build from an associative array, optionally renaming keys |
| fromRow(array $row, array $columnMap = []) | Alias of fromArray for DB rows |
| hydrate(array $data) | Merge data into the object |
| applyColumnMap(array $map) | Rename properties in place (oldKey => newKey) |
| set(name, value) / get(name, default) / has(name) / remove(name) | Property access |
| toArray() | Return the underlying property array |
| getJsonString() / jsonSerialize() | JSON representation |
| applyFilterDefinition(array $def) | Validate values via filter_var_array |
| count() | Number of properties |

## Column-name mapping

Database columns are often snake_case while PHP properties are camelCase.
Pass a map to fromArray/fromRow or call applyColumnMap:

```php
$o = MagicObject::fromArray(
    ["user_id" => 7, "full_name" => "Aina"],
    ["user_id" => "id", "full_name" => "name"]
);
// $o->id === 7, $o->name === "Aina"
```

## Notes

- __isset() checks array_key_exists, so a property set to null is still
  considered present. This fixes the legacy bug where isset($name) returned
  true for any non-null argument.
- MagicInput (in Mandryn\http) extends MagicObject and adds input
  validation against a definition list. It is decoupled from superglobals and
  database connections, so it can be unit-tested and reused in any SAPI.

## See also

- [Query](./Query) -- SQL string builder
- [DBQueryi](./DBQueryi) -- PDO-backed executor
- [MagicInput (legacy)](./MagicInput-v1.4.2) -- legacy global-namespace version