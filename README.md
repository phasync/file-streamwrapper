# phasync/file-streamwrapper

> **Status: not usable with any released phasync.** This package hooks in through
> `phasync::onEnter()` and `phasync::onExit()`, which existed only in phasync's 1.x pre-releases
> and were removed before phasync 2.0. Its only tags are pre-releases (0.0.1-rc1, 1.0.0-rc1) and
> it requires `phasync/phasync: dev-main`, so `composer require phasync/file-streamwrapper` fails
> under the default `minimum-stability: stable` ("Could not find a version ... matching your
> minimum-stability"), and would not work if it installed.
>
> For file I/O that does not block other coroutines, load the phasync extension
> ([ext-phasync](https://github.com/phasync/ext-phasync)): inside a coroutine, `fopen()`'d files,
> `file_get_contents()`, `file_put_contents()` and the other file functions wait cooperatively,
> with no package and no code changes.

`phasync/file-streamwrapper` is a PHP package that makes all disk IO operations asynchronous transparently, when used within a phasync coroutine. This package allows you to perform file operations like reading and writing files asynchronously, improving the efficiency of your I/O-bound tasks.

## Installation

You can install the package via Composer. There is configuration needed as it automatically configures itself to be enabled inside coroutines and disables itself outside of coroutines.

```bash
composer require phasync/file-streamwrapper
```

## Usage

When installing this package, async file:// IO is automatically enabled inside phasync coroutines. It does not interfere with IO outside of coroutines.

## Example

Here's an example of how to use phasync/file-streamwrapper within the phasync coroutine framework:

```php
<?php

require 'vendor/autoload.php';

// Example usage within phasync coroutine framework
phasync::run(function() {
    phasync::go(function() {
        $data = file_get_contents("some-path");
        // Handle the data
        echo "Data from some-path: " . $data . PHP_EOL;
    });

    phasync::go(function() {
        $data = file_get_contents("other-path");
        // Handle the data
        echo "Data from other-path: " . $data . PHP_EOL;
    });
});
```

In this example, two files are read asynchronously using file_get_contents within phasync coroutines. The custom stream wrapper ensures that these file operations are non-blocking and efficient.

## License

This package is open-source and licensed under the MIT License.

## Contributing

Contributions are welcome! Please submit pull requests or open issues for any bugs or feature requests.

## Contact

For any questions or inquiries, please open an issue on the GitHub repository.