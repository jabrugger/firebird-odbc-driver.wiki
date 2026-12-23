**English** | [Español](Home-es)

# Firebird ODBC driver

Community fork of the Firebird ODBC driver, maintained by Jorge Andrés Brugger. It is not an official Firebird Foundation release. The driver is the work of many people: see [CREDITS.md](https://github.com/jabrugger/firebird-odbc-driver/blob/master/CREDITS.md).

## Status

Version **4.0.0-rc1** is prepared and being tested. It has **not been published yet**. It keeps the driver name, so it installs over 3.0 and 3.5 and existing DSNs keep working.

- [Release notes for 4.0.0-rc1](https://github.com/jabrugger/firebird-odbc-driver/blob/master/docs/releases/v4.0.0-rc1.md): what changes, what can affect your application and the known limitations.
- [Open issues](https://github.com/jabrugger/firebird-odbc-driver/issues)
- [Audit log](https://github.com/jabrugger/firebird-odbc-driver/blob/master/docs/audit/README.md)

## Compatibility

Firebird 3.0 or later. Latest run on Windows x64, at commit [c444ef0](https://github.com/jabrugger/firebird-odbc-driver/commit/c444ef0):

| Firebird | Passed | Skipped | Failed |
| --- | ---: | ---: | ---: |
| 3.0.14 | 671 | 7 | 0 |
| 4.0.7 | 678 | 0 | 0 |
| 5.0.4 | 678 | 0 | 0 |

The seven skipped cases need Firebird 4 or later. CI also builds and tests on Windows and Linux, including AddressSanitizer and UndefinedBehaviorSanitizer on Linux.

[Compatibility history](Compatibility)

## Reference

The ODBC specification is the primary reference. Where it leaves behavior open, compare with Microsoft ODBC Driver for SQL Server and document any engine-specific differences.
