# Firebird ODBC driver

## Compatibility testing

The fork's first remediation build was tested on Windows x64 with Firebird **3.0.14, 4.0.7 and 5.0.4**. These cover all maintained major versions listed on the [Firebird downloads page](https://www.firebirdsql.org/en/downloads/) on 2026-12-20. Each engine used its own embedded client and fresh UTF8 database.

[Compatibility matrix, results and limitations](Compatibility) · [First fixes in PR #64](https://github.com/jabrugger/firebird-odbc-driver/pull/64)

## Audit and priorities

- [ODBC audit and test evidence](https://github.com/jabrugger/firebird-odbc-driver/pull/53)
- [Remediation plan and community changes](https://github.com/jabrugger/firebird-odbc-driver/issues/63)

The ODBC specification is the primary reference. Where it leaves behavior open, compare with Microsoft ODBC Driver for SQL Server and document any engine-specific differences.
