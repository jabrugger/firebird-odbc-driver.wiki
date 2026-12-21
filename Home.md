# Firebird ODBC driver

## Compatibility testing

[Draft PR #66](https://github.com/jabrugger/firebird-odbc-driver/pull/66) was tested on Windows x64 across the three maintained Firebird major versions in the 2026-12-20 matrix. The same DLL ran against fresh UTF8 databases. A separate local server tested password rejection for each version.

| Firebird | Passed | Skipped | Failed |
| --- | ---: | ---: | ---: |
| 3.0.14 | 480 | 7 | 0 |
| 4.0.7 | 487 | 0 | 0 |
| 5.0.4 | 487 | 0 | 0 |

Only seven cases requiring Firebird 4+ skip on 3. Of the prior 143 common skips, 118 now pass by the same name, 22 were replaced or consolidated and three assumed a nonexistent extension.

[Compatibility matrix and limitations](Compatibility) | [Per-case evidence](https://github.com/jabrugger/firebird-odbc-driver/blob/a642a34a8dded8cd94704d1d19ad11f89c29ee49/audit/2026-12-20/firebird-matrix-restored.json) | [Earlier PR #64](https://github.com/jabrugger/firebird-odbc-driver/pull/64) | [PR #65](https://github.com/jabrugger/firebird-odbc-driver/pull/65)

## Audit and priorities

- [ODBC audit and test evidence](https://github.com/jabrugger/firebird-odbc-driver/pull/53)
- [Remediation plan and community changes](https://github.com/jabrugger/firebird-odbc-driver/issues/63)

The ODBC specification is the primary reference. Where it leaves behavior open, compare with Microsoft ODBC Driver for SQL Server and document any engine-specific differences.
