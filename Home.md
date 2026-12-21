# Firebird ODBC driver

## Compatibility testing

[Draft PR #67](https://github.com/jabrugger/firebird-odbc-driver/pull/67) was tested on Windows x64 across the three maintained Firebird major versions in the 2026-12-20 matrix. The same DLL ran against fresh UTF8 databases. A separate local server tested password rejection for each version.

| Firebird | Passed | Skipped | Failed |
| --- | ---: | ---: | ---: |
| 3.0.14 | 493 | 7 | 0 |
| 4.0.7 | 500 | 0 | 0 |
| 5.0.4 | 500 | 0 | 0 |

The 500-case suite adds 13 regressions since [PR #66](https://github.com/jabrugger/firebird-odbc-driver/pull/66). All 13 passed on every engine. Coverage includes bounded connection strings, password handling, saved file DSNs, numeric conversion and fetch status per row.

**Reconnection change.** Pass literal passwords separately when reusing a completed string or saved file DSN. The driver omits the password from these outputs.

Only seven cases requiring Firebird 4+ skip on 3. Of the prior 143 common skips, 118 now pass by the same name, 22 were replaced or consolidated and three assumed a nonexistent extension.

[Compatibility matrix and limitations](Compatibility) | [Per-case evidence](https://github.com/jabrugger/firebird-odbc-driver/blob/28b5185656abb442fe60f4d225073fb5eb7810ca/audit/2026-12-20/firebird-matrix-connection-safety.json) | [Earlier PR #64](https://github.com/jabrugger/firebird-odbc-driver/pull/64) | [PR #65](https://github.com/jabrugger/firebird-odbc-driver/pull/65)

## Audit and priorities

- [ODBC audit and test evidence](https://github.com/jabrugger/firebird-odbc-driver/pull/53)
- [Remediation plan and community changes](https://github.com/jabrugger/firebird-odbc-driver/issues/63)

The ODBC specification is the primary reference. Where it leaves behavior open, compare with Microsoft ODBC Driver for SQL Server and document any engine-specific differences.
