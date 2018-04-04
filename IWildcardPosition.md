An interface with set of constants to set location of wildcard(%/_) in SQL LIKE operator.

- PREPEND
- APPEND
- ENCLOSE
- NONE

These constants can be access via scope resolution operator. Example to access PREPEND is as follow:

```php
$wildcardPosition=IWildcardPosition::PREPEND;
```