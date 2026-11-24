> **Legacy layer.** This interface is part of the global-namespace
> `src/mandryn_v1/` code — still shipped in 6.x. The modern namespaced core is
> covered on [Home](./Home).

An interface with set of constants to indicate order of record set returns by a query.

- ASC
- DESC

These constants can be access via scope resolution operator. Example to access ASC is as follow:

```php
$columnSortOrder=IColumnSortOrder::ASC;
```