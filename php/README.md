# Disposable Phone Number Checker API - PHP Package

Disposable Phone Number Checker is a phone fraud API that flags temporary, burner and virtual phone numbers published on SMS-receiving sites. Pass a number in E.164 format to check whether it is disposable and see the date it was first seen on those lists.

## Installation

Install via Composer:

```bash
composer require apiverve/disposablephone
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```php
<?php

require_once 'vendor/autoload.php';

use APIVerve\Disposablephone\Client;

// Initialize the client
$client = new Client('YOUR_API_KEY');

// Make a request
$response = $client->execute([
    'phone' => '+12085813945',
    'country' => 'US'
]);

// Print the response
print_r($response);
```


### Error Handling

```php
use APIVerve\Disposablephone\Client;
use APIVerve\Disposablephone\Exceptions\APIException;
use APIVerve\Disposablephone\Exceptions\ValidationException;

try {
    $response = $client->execute(['phone' => '+12085813945', 'country' => 'US']);
    print_r($response['data']);
} catch (ValidationException $e) {
    echo "Validation error: " . implode(', ', $e->getErrors());
} catch (APIException $e) {
    echo "API error: " . $e->getMessage();
    echo "Status code: " . $e->getStatusCode();
}
```

### Debug Mode

```php
// Enable debug logging
$client = new Client(
    apiKey: 'YOUR_API_KEY',
    debug: true
);
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "phone": "+12085813945",
    "isDisposable": true,
    "firstSeen": "2024-01-30",
    "listedInRange": 12,
    "isRiskyRange": true,
    "interpretedAs": "+12085813945"
  }
}
```

## Requirements

- PHP 7.4 or higher
- Guzzle HTTP client

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/disposablephone?utm_source=packagist&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/disposablephone?utm_source=php&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/disposablephone?utm_source=php&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This package is available under the [MIT License](LICENSE).
