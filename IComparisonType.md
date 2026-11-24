> **Legacy layer.** This interface is part of the global-namespace
> `src/mandryn_v1/` code — still shipped in 6.x. The modern namespaced core is
> covered on [Home](./Home).

An interface with set of constants to set type of supported SQL comparison operator.

- EQUAL_TO
- NOT_EQUAL_TO
- GREATER_THAN
- GREATER_THAN_OR_EQUAL_TO
- LESS_THAN
- LESS_THAN_OR_EQUAL_TO
- STRING_LIKE

These constants can be access via scope resolution operator. Example to access EQUAL_TO is as follow:

```php
$comparisonType=IComparisonType::EQUAL_TO;
```
