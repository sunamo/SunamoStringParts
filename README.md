# SunamoStringParts

## Short description

Knihovna pro odstraňování nebo ponechávání částí řetězce podle pozice podřetězce v něm. Součást sbírky pinp s testy a Runnerem.


Removing / keeping parts of a string according to the position of a substring in it.

## Overview

SunamoStringParts is part of the Sunamo package ecosystem, providing modular, platform-independent utilities for .NET development.

## Main Components

### Key Classes

- **SHParts**

### Key Methods

- `RemoveAfterLast(text, delimiter)` - Removes everything after the last occurrence of the delimiter
- `RemoveAfterFirst(text, delimiter)` - Removes everything after the first occurrence of the delimiter (char or string overload)
- `RemoveAfterFirstChar(text, delimiter)` - Removes everything after the first char delimiter
- `RemoveAfterFirstFunc(text, predicate, allowedCharacters)` - Removes after the first char matching the predicate
- `KeepAfterFirst(text, delimiter, isKeepingDelimiter)` - Keeps only the part after the first occurrence of the delimiter
- `KeepAfterLast(text, delimiter)` - Keeps only the part after the last occurrence of the delimiter

## Installation

```bash
dotnet add package SunamoStringParts
```

## Dependencies

- **Microsoft.Extensions.Logging.Abstractions**

## Package Information

- **Package Name**: SunamoStringParts
- **Target Frameworks**: net10.0;net9.0;net8.0
- **Category**: Platform-Independent NuGet Package

## Related Packages

This package is part of the Sunamo package ecosystem. For more information about related packages, visit the main repository.

## License

MIT - See the repository root for license information.

<!-- sunamo:test-coverage:start -->
## Test coverage

| Metric | Value |
|---|---|
| Method | static |
| Test projects | 1 |
| Public types referenced by tests | 1/1 (100.0 %) |
| Public methods referenced by tests | 6/6 (100.0 %) |
| Line coverage | n/a |
| Branch coverage | n/a |
| Generated (UTC) | 2026-11-22 21:24 |

<!-- sunamo:test-coverage:data {"package":"SunamoStringParts","container":"pinp","testProjects":1,"publicTypes":1,"typesReferencedByTests":1,"publicMethods":6,"methodsReferencedByTests":6,"lineRate":null,"branchRate":null,"method":"static","generatedUtc":"2026-11-22 21:24"} -->
<!-- sunamo:test-coverage:end -->
