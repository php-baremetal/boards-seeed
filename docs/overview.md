---
eyebrow: 'Package · Boards'
lede:    'The board file of the Seeed Studio XIAO ESP32-S3, with its pin names, read by the esp32 SDK from boards/esp32/ once the package is installed. No code, no requirements.'
see_also:
  - { href: './boards/seeed-xiao-esp32s3.md', meta: 'Board' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/supported-boards.md', meta: 'SDK', label: 'Supported boards' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-files.md', meta: 'SDK', label: 'Board files' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md', meta: 'SDK', label: 'Board overrides' }
  - { href: 'https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/reference/options.md', meta: 'SDK', label: 'Options' }
prev: { label: 'No previous page', href: '#' }
next: { label: 'Seeed Studio XIAO ESP32-S3', href: './boards/seeed-xiao-esp32s3.md' }
---

# Seeed Studio boards

boards-seeed is a board package (Composer type `bm-boards`): a set of board files and nothing else. A project
that requires it can name its board in `extra.baremetal.board`, as it names a board of the SDK. The esp32 SDK
reads the files in `boards/esp32/` and checks each one against its chips, exactly as it checks its own boards.

The package describes the Seeed Studio XIAO ESP32-S3. It is not made or endorsed by Seeed Studio.

## Requirements

None. The package requires neither the SDK nor any driver, and its `composer.json` has no `extra.baremetal`.
Whether a board fits the SDK in use is decided when the SDK loads it: a board that names a chip, a PSRAM type or a
block type the SDK does not support stops the build with a message that starts with the package and the file
(`php-baremetal/boards-seeed: boards/esp32/<file>.json: ...`). The `pins` key of the board file needs an SDK
that reads board files of spec 1.5 or later (esp32 SDK 2.0).

## Install

<!-- @code-block language="bash" label="in the project folder" -->
```bash
composer require php-baremetal/boards-seeed
```
<!-- @endcode-block -->

`phpbm init` lists this board next to the SDK's (the SDK names this package in `board-packages` of its
`sdk.json`) and, when you pick it, writes the package into the project's `require` and proposes the drivers of the
board's blocks. The conductor installs the package into `.phpbm/packages/` and writes it into the manifest; the
build compiles nothing of it.

<!-- @code-block language="json" label="composer.json" -->
```json
{
  "name": "acme/xiao-blink",
  "type": "project",
  "repositories": [
    { "type": "composer", "url": "https://repository.php-baremetal.com", "canonical": true }
  ],
  "require": {
    "php-baremetal/conductor": "^1.0",
    "php-baremetal/boards-seeed": "^1.0",
    "php-baremetal/ext-sys": "^1.0",
    "php-baremetal/ext-gpio": "^1.0"
  },
  "config": {
    "allow-plugins": { "php-baremetal/conductor": true },
    "platform": { "php": "8.5.13" }
  },
  "extra": {
    "baremetal": {
      "sdk": "esp32@^2.0",
      "board": "seeed-xiao-esp32s3",
      "runtime": "init-loop",
      "storage": "embedded"
    }
  }
}
```
<!-- @endcode-block -->

## Boards

| Board id | Product | Chip | PSRAM | Flash | Blocks |
| --- | --- | --- | --- | --- | --- |
| [`seeed-xiao-esp32s3`](./boards/seeed-xiao-esp32s3.md) | Seeed Studio XIAO ESP32-S3 | ESP32-S3 | octal | 8 MB | `network` wifi, `i2c` i2c |

The board is built on the ESP32-S3R8 (8 MB of octal PSRAM in the chip) with 8 MB of flash, and has the console on
the native USB port behind the USB-C connector (`usb-jtag`). The XIAO ESP32-S3 Sense (camera, microphone,
microSD) and the XIAO ESP32-S3 Plus (16 MB of flash) are not described by this package.

## Pin names

The board file has a `pins` key: the names printed on the board (`D0`–`D10`), the analog and touch names of the
Arduino core (`A0`–`A10`, `T1`–`T9`) and its bus and LED names (`LED_BUILTIN`, `SDA`, `SCK`, ...), each with its
GPIO number. Two things use them:

- **PHP.** The firmware registers the class `Baremetal\Board\Pin` with one integer constant per name:
  `Pin::D10` is `9`, `Pin::A0` is `1`. With the SDK option `board-constants` set to `global`, the same names are
  also global constants (`D10`, `A0`). Any function that takes a GPIO number takes them, for example `gpio_mode()`
  and `gpio_write()` of [ext-gpio](package:php-baremetal/ext-gpio).
- **Blocks.** A block value of the same file can name a pin instead of a number: the `i2c` block says
  `"sda": "D4"`, and the SDK reads GPIO 5. Values of board overrides are resolved with the same names.

<!-- @code-block language="php" label="main.php" -->
```php
<?php
use Baremetal\Board\Pin;

function setup(): void
{
    gpio_mode(Pin::LED_BUILTIN, GPIO_OUTPUT);
}

function loop(int $tick): void
{
    gpio_write(Pin::LED_BUILTIN, $tick % 2);
    delay(500); // ext-sys
}
```
<!-- @endcode-block -->

<!-- @code-block language="json" label="composer.json, extra.baremetal, with global names" -->
```json
{
  "sdk": "esp32@^2.0",
  "board": "seeed-xiao-esp32s3",
  "runtime": "init-loop",
  "storage": "embedded",
  "options": {
    "board-constants": "global"
  }
}
```
<!-- @endcode-block -->

With that option the script writes `gpio_mode(LED_BUILTIN, GPIO_OUTPUT)`. The full table of names is on the
[board page](./boards/seeed-xiao-esp32s3.md).

## Catalog

`boards/catalog.json` gives, for each board, the Seeed Studio wiki page (`docs`) and a product photo (`photo`),
both online URLs, grouped by SDK name and keyed by board id. The package registry site uses it to link and show
the boards; the build does not read it, and it sits outside `boards/esp32/`, so the SDK does not take it for a
board.

## Blocks and their drivers

A board's `network` block is handled by the SDK itself; the script connects to Wi-Fi with ext-wifi. The `i2c`
block is read by a driver package, which the project requires itself: a block without its driver is left alone.
The drivers name the blocks they handle in `extra.baremetal.board-blocks`.

| Block | Type | Package | Boards |
| --- | --- | --- | --- |
| `network` | `wifi` | [ext-wifi](package:php-baremetal/ext-wifi) (to connect from PHP) | Seeed Studio XIAO ESP32-S3 |
| `i2c` | `i2c` | [ext-i2c](package:php-baremetal/ext-i2c) | Seeed Studio XIAO ESP32-S3 |

The pin names need no driver: `Baremetal\Board\Pin` is registered by the firmware for every board.

## Board ids

The id is the file name without `.json`. If another source installed in the project (the SDK or another board
package) defines the same id, the short id is refused and the message names both sources; the long form picks
this package: `"board": "php-baremetal/boards-seeed:seeed-xiao-esp32s3"`.

A project changes the pins of a block, or adds a block, with
[board overrides](https://github.com/php-baremetal/php-esp32-sdk/blob/master/docs/boards/board-overrides.md), without editing the file.
Overrides cannot add or change pin names.
