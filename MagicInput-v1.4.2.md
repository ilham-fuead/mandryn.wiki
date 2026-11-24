> **Legacy layer.** This page documents the global-namespace code in
> `src/mandryn_v1/` — still shipped in 6.x with its historical API. The modern
> namespaced core (`Mandryn\db`, `Mandryn\http`, `Mandryn\Mcp`) is covered on
> [Home](./Home).

**MagicInput Class Documentation**

The MagicInput class is a powerful tool for handling and sanitizing input data in PHP applications. It provides methods for processing various types of inputs, including GET and POST data, raw JSON, and HTTP headers, with seamless integration for database operations.

### Key Features

1. Input Definition and Validation
2. Automatic Input Sanitization
3. Database Operation Safety
4. HTTP Header Handling
5. Input Aliasing for Database Integration

### Main Methods

#### setInputsDefinition(array $InputsDefinition, $removeNonDefineInput = true)

Defines the expected input structure, types, and optional aliases.

```php
$magicInput->setInputsDefinition([
    ['username', 's', true, 'user_name'],  // String, required, with alias
    ['age', 'i', false, 'user_age'],       // Integer, optional, with alias
    ['email', 'e', true, 'user_email'],    // Email, required, with alias
    ['Content-Type', 'h', true, '']            // Header, required
]);
```

#### isInputsComplied()

Checks if all inputs comply with the defined structure.

```php
if ($magicInput->isInputsComplied()) {
    // Process compliant input
} else {
    // Handle non-compliant input
}
```

#### sanitizeInputsForDBoperations(DBQuery $DBQueryObj)

Prepares input data for safe database operations.

```php
$magicInput->sanitizeInputsForDBoperations($dbQueryObject);
```

#### copy_GET_properties($apply_sanitize = true)

Copies and optionally sanitizes GET parameters.

```php
$magicInput->copy_GET_properties();
```

#### copy_POST_properties($apply_sanitize = true)

Copies and optionally sanitizes POST parameters.

```php
$magicInput->copy_POST_properties();
```

#### copy_RAW_JSON_properties($apply_sanitize = true)

Processes raw JSON input from the request body.

```php
$magicInput->copy_RAW_JSON_properties();
```

#### copy_request_header_properties($apply_sanitize = true)

Captures and optionally sanitizes HTTP request headers.

```php
$magicInput->copy_request_header_properties();
```

### Input Types

When defining inputs, use these type codes:

- `i`: Integer
- `f`: Float
- `n`: Numeric (integer/float)
- `d`: Date (yyyy-mm-dd)
- `dt`: Datetime (yyyy-mm-dd HH:mm:ss)
- `s`: String
- `e`: E-mail
- `h`: Request Header (allows alphanumeric characters and some special characters)
- `hs`: Secure Request Header (stricter validation than 'h')
- `u`: Unknown

Special handling for 'h' and 'hs' types:
- When the input type is 'h' or 'hs', the input name is automatically converted to uppercase and hyphens are replaced with underscores to match PHP's $_SERVER keys for headers.
- The 'hs' type applies additional security checks to ensure the header value only contains safe characters.

### Input Aliases and Database Integration

When defining inputs, you can specify an alias for each input. This is particularly useful when integrating with database operations.

```php
$magicInput->setInputsDefinition([
    ['username', 's', true, 'user_name'],  // 'user_name' is the alias
    ['email', 'e', true, 'user_email'],
    ['age', 'i', false, 'user_age']
]);
```

The MagicInput class is designed to work seamlessly with the DBCommand class for database operations. When using aliases in your input definitions, these aliases can be directly used in DBCommand importInputColumns method.

Example of integration with DBCommand:

```php
$magicInput->setInputsDefinition([
    ['username', 's', true, 'user_name'],
    ['email', 'e', true, 'user_email'],
    ['age', 'i', false, 'user_age'],
    ['Ilham-Token', 'h', false, 'user_age']
]);

$magicInput->copy_POST_properties();

if ($magicInput->isInputsComplied()) {
    $magicInput->sanitizeInputsForDBoperations($dbQueryObject);

    $DBCmd = new DBCommand($DBQueryObj);
    $DBCmd->setUPDATEtoTable('tblUser');

    /** TODO: Use MagicInput inputs as inputs for DBCommand operation */
    /** TODO: To exclude any request headers as input integration, header name must be in UPPERCASE. 
              For other input type retain as in input definition */
    $DBCmd->importInputColumns($inputObj,['ILHAM_TOKEN']);
    $DBCmd->addConditionStatement('icno', $inputObj->icno, IFieldType::STRING_TYPE);

    echo $DBCmd->getSQLstring();
}
```

### Best Practices

1. Always define your expected inputs using `setInputsDefinition()`.
2. Check input compliance with `isInputsComplied()` before processing.
3. Use `sanitizeInputsForDBoperations()` before performing database operations.
4. Leverage type-specific methods for different input sources (GET, POST, JSON, Headers).
5. Use aliases to maintain consistency between input names and database field names.
6. Use the 'hs' type for headers that require stricter security validation.

### Benefits of Using MagicInput

1. **Input Validation**: Automatically validates inputs against defined types and requirements.
2. **Sanitization**: Provides built-in sanitization for various input types, including database operations.
3. **Flexibility**: Handles multiple input sources (GET, POST, JSON, Headers) with consistent methods.
4. **Security**: Enhances application security by providing strict input handling and sanitization.
5. **Database Integration**: Seamlessly integrates with database operations through the use of aliases.
6. **Maintainability**: Centralizes input handling logic, making it easier to maintain and update.

This documentation provides a comprehensive overview of the MagicInput class's features and usage. For more detailed information on specific methods or advanced usage, please refer to the inline documentation in the class file.