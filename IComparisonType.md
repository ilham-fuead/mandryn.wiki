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
