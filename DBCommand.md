> **Legacy layer.** This page documents the global-namespace code in
> `src/mandryn_v1/` — still shipped in 6.x with its historical API. The modern
> namespaced core (`Mandryn\db`, `Mandryn\http`, `Mandryn\Mcp`) is covered on
> [Home](./Home).

### i. Initializing DBCommand object. 

>"Need DBQuery object as parameter"

```php
$DBCmd=new DBCommand($DBQueryObj);
```

### ii. Insert Command 

```php
const TABLE_NAME='friend';

/* Set table to insert */
$DBCmd->setINSERTintoTable(TABLE_NAME);
```

Use **addINSERTcolumn** method to configure field for insertion.

This method expect *3 parameters* which are:

| Parameter | Type | Remarks |
| :---:     | ---  | ---     |
| field_name | string | Name match DB field name |
| field_value | mixed | Value for field |
| field_type | string | May use constant IFieldType::*  |

Parameter **field_type** can have any following value:

* `IFieldType::STRING_TYPE`
* `IFieldType::INTEGER_TYPE`
* `IFieldType::FLOAT_TYPE`
* `IFieldType::DATETIME_TYPE`
* `IFieldType::UNKNOWN`

Example 1 : Composing fields to insert line by line

```php
const FIELD1_NAME='first_name';
const FIELD1_VALUE='Ilham';
const FIELD1_TYPE= IFieldType::STRING_TYPE;

const FIELD2_NAME='last_name';
const FIELD2_VALUE='Fuead';
const FIELD2_TYPE= IFieldType::STRING_TYPE;

const FIELD3_NAME='date_of_birth';
const FIELD3_VALUE='1979-1-29';
const FIELD3_TYPE= IFieldType::DATETIME_TYPE;

$DBCmd->addINSERTcolumn(FIELD1_NAME, FIELD1_VALUE, FIELD1_TYPE);
$DBCmd->addINSERTcolumn(FIELD2_NAME, FIELD2_VALUE, FIELD2_TYPE);
$DBCmd->addINSERTcolumn(FIELD3_NAME, FIELD3_VALUE, FIELD3_TYPE);
```

Example 2 : Composing fields to insert  programmaticly (array iteration) 

```php
$fields = [
    [
        'name' => 'first_name',
        'value' => 'Ilham',
        'type' =>IFieldType::STRING_TYPE
    ],
    [
        'name' => 'last_name',
        'value' => 'Fuead',
        'type' =>IFieldType::STRING_TYPE
    ],
    [
        'name' => 'date_of_birth',
        'value' => '1989-10-4',
        'type' =>IFieldType::DATETIME_TYPE
    ]
];

/* Populating addINSERTcolumn method */
foreach($fields as $field){
    $DBCmd->addINSERTcolumn($field['name'], $field['value'], $field['type']);
}
```

Example 3 : Composing fields to insert via MagicInput integration

```php
/* Check if inputs supplied by MagicInput complied with definition */
if ($inputObj->isInputsComplied()) {

    /* Populating addINSERTcolumn method seamlessly via MagicInput object injection */
    $DBCmd->importInputColumns($inputObj);    
}
```

```php
/* Execute command */
$DBCmd->executeQueryCommand(); 

/* Check if command is successfull */
if($DBCmd->getExecutionStatus()===true){
    /* retrieving inserted id */
    $insertedId=$DBCmd->getInsertID();
    echo "Inserted ID: $insertedId";
}else{
    $error_no=$DBCmd->getErrno();
    $error_message=$DBCmd->getError();
    echo "$error_no: $error_message";
}
```

### ii. Update Command 

```php
const TABLE_NAME='friend';

/* Set table to insert */
$DBCmd->setUPDATEtoTable(TABLE_NAME);
```

Use **addUPDATEcolumn** method to configure field for updating.

This method expect *3 parameters* which are:

* _field_name_
* _field_value_
* _field_type_

Parameter field_type can have any following value:

* `IFieldType::STRING_TYPE`
* `IFieldType::INTEGER_TYPE`
* `IFieldType::FLOAT_TYPE`
* `IFieldType::DATETIME_TYPE`
* `IFieldType::UNKNOWN`

Example 1 : Composing fields to update

```php
const FIELD1_NAME='first_name';
const FIELD1_VALUE='Ilham';
const FIELD1_TYPE= IFieldType::STRING_TYPE;

const FIELD2_NAME='e_mail';
const FIELD2_VALUE='ilham@mandryn.net';
const FIELD2_TYPE= IFieldType::STRING_TYPE;

$DBCmd->addUPDATEcolumn(FIELD1_NAME, FIELD1_VALUE, FIELD1_TYPE);
$DBCmd->addUPDATEcolumn(FIELD2_NAME, FIELD2_VALUE, FIELD2_TYPE);
```

Use **addConditionStatement** method to configure condition field for updating.

This method expect **4** mandatory & **2** optional parameters which are:

* _field_name_
* _field_value_
* _field_type_
* _field_condition_operator_
* _field_comparison_type_ [optional]
* _field_wildcard_position_ [optional]

Parameter field_type can have any following value:

* `IFieldType::STRING_TYPE`
* `IFieldType::INTEGER_TYPE`
* `IFieldType::FLOAT_TYPE`
* `IFieldType::DATETIME_TYPE`
* `IFieldType::UNKNOWN`

Parameter field_condition_operator can have any following value:

* `IConditionOperator::NONE` (default)
* `IConditionOperator::AND_OPERATOR`
* `IConditionOperator::OR_OPERATOR`

Parameter field_comparison_type can have any following value:

* `IComparisonType::EQUAL_TO` (default)
* `IComparisonType::NOT_EQUAL_TO`
* `IComparisonType::GREATER_THAN`
* `IComparisonType::GREATER_THAN_OR_EQUAL_TO`
* `IComparisonType::LESS_THAN`
* `IComparisonType::LESS_THAN_OR_EQUAL_TO`
* `IComparisonType::STRING_LIKE`

Parameter field_wildcard_position can have any following value:

* `IWildcardPosition::NONE` (default)
* `IWildcardPosition::PREPEND`
* `IWildcardPosition::APPEND`
* `IWildcardPosition::ENCLOSE`

Example 1 : Composing condition fields to update

```php
const FIELD1_NAME='first_name';
const FIELD1_VALUE='Ilham';
const FIELD1_TYPE= IFieldType::STRING_TYPE;
const FIELD1_CONDITION_OPERATOR= IConditionOperator::NONE;
const FIELD1_COOMPARISON_TYPE= IComparisonType::STRING_LIKE;
const FIELD1_WILDCARD_POS= IWildcardPosition::ENCLOSE;

const FIELD2_NAME='id';
const FIELD2_VALUE=5;
const FIELD2_TYPE= IFieldType::INTEGER_TYPE;
const FIELD2_CONDITION_OPERATOR= IConditionOperator::OR_OPERATOR;

/* 1st condition must have condition operator set to NONE since no other */
/* condition exist previously  to combine */
$DBCmd->addConditionStatement(FIELD1_NAME, FIELD1_VALUE, FIELD1_TYPE, FIELD1_CONDITION_OPERATOR, FIELD1_COOMPARISON_TYPE, FIELD1_WILDCARD_POS);

/* 2nd condition will have dafault value for comparion type(EQUAL_TO) and */
/* wildcard position(NONE) */
$DBCmd->addConditionStatement(FIELD2_NAME, FIELD2_VALUE, FIELD2_TYPE, FIELD2_CONDITION_OPERATOR);
```
Sending sql execution to DB and checking execution status  

```php
/* Execute command */
$DBCmd->executeQueryCommand(); 

/* Check if command is successfull */
if($DBCmd->getExecutionStatus()===true){
    /* Retrieving affected row count on update */
    $rowCount=$DBCmd->getAffectedRowCount();
    echo "Successfully! $rowCount records updated!";
}else{
    $error_no=$DBCmd->getErrno();
    $error_message=$DBCmd->getError();
    echo "$error_no: $error_message";
}
```