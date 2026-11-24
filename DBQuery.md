> **Legacy layer.** This page documents the global-namespace code in
> `src/mandryn_v1/` — still shipped in 6.x with its historical API. The modern
> namespaced core (`Mandryn\db`, `Mandryn\http`, `Mandryn\Mcp`) is covered on
> [Home](./Home).

### Opening connection

```php
$DBQueryObj=new DBQuery($host, $username, $password, $database_name);
```

### Assigning SQL string

```php
$sql= <<<SQL
SELECT first_name,last_name
FROM friend
SQL;

$DBQueryObj->setSQL_Statement($sql);
```

### Returning/displaying assigned SQL string

```php
/* As input to other method or direct output (with echo) */
echo $DBQueryObj->getSqlString();
```

### Executing database query

```php
$DBQueryObj->runSQL_Query();
```

### Checking return recordset from executed query

```php
if($DBQueryObj->isHavingRecordRow()){

}
```

### Retrieving recordset from database query

#### i. Using **fetchRow** method

>"Suitable for medium to high volume result return recordset query."

```php
if($DBQueryObj->isHavingRecordRow()){
    while($row=$DBQueryObj->fetchRow()){
        /* Manipulating array $row here */    
    }
}
```

#### ii. Using **yieldRow** method

>"Very fast return query. Suitable for small set return recordset. Example for UI dropdown binding etc."

```php
foreach ($DBQueryObj->yieldRow() as $row){
    $rows[]=$row;
}
/* Manipulating array $rows here */  
```

#### iii. Using **getRowsInArray** method

>"Returning full result recordset in an array format. Suitable for inter-component usage."

```php
/* as input to other method or component */
printAsCSV($DBQueryObj->getRowsInArray());
```

#### iv. Using **getRowsInJSON** method

>"Returning result recordset in JSON string format. Suitable for AJAX, xmlHttpRequest & Promise type application."

```php
/* as input to other method or direct output (with echo) */
echo $DBQueryObj->getRowsInJSON();
```