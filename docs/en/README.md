<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# uuid

**Create, parse and compare UUIDs**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

128-bit identifiers that can be created on any machine without coordination, as defined by RFC 9562.

## Features

- Version 4: random
- Version 7: ordered by creation time, which suits database keys
- Parsing, canonical text, version and variant
- The nil and maximum identifiers

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add uuid
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `uuid` | `معرف_فريد` | Identifiers, parsing and text |
| `uuid.generate` | `معرف_فريد.توليد` | Creating new identifiers |

## Notes

- Random bits come from the operating system.

## License

[MIT](../../LICENSE)
