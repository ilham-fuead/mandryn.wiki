> **Legacy layer.** This interface is part of the global-namespace
> `src/mandryn_v1/` code — still shipped in 6.x. The modern namespaced core is
> covered on [Home](./Home).

An interface with set of constants to set data type for fields/column use in SQL.

- STRING_TYPE
- INTEGER_TYPE
- FLOAT_TYPE
- DATETIME_TYPE
- UNKNOWN

These constants can be access via scope resolution operator. Example to access INTEGER_TYPE is as follow:

```php
$fieldType=IFieldType::INTEGER_TYPE;
```


