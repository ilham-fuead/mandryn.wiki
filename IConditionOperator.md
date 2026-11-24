> **Legacy layer.** This interface is part of the global-namespace
> `src/mandryn_v1/` code — still shipped in 6.x. The modern namespaced core is
> covered on [Home](./Home).

An interface with set of constants to indicate operator use to combine between 2 or more SQL conditions.

- AND_OPERATOR
- OR_OPERATOR
- NONE

These constants can be access via scope resolution operator. Example to access AND_OPERATOR is as follow:

```php
$conditionOperator=IConditionOperator::AND_OPERATOR;
```