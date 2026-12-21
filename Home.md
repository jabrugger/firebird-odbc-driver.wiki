# Firebird ODBC driver

## Compatibility testing

[Draft PR #70](https://github.com/jabrugger/firebird-odbc-driver/pull/70) was tested on Windows x64 across the three maintained Firebird major versions in the 2026-12-20 matrix. The same DLL ran against fresh UTF8 databases. A separate local server tested password rejection for each version.

| Firebird | Passed | Skipped | Failed |
| --- | ---: | ---: | ---: |
| 3.0.14 | 520 | 7 | 0 |
| 4.0.7 | 527 | 0 | 0 |
| 5.0.4 | 527 | 0 | 0 |

The 527-case suite adds eight tests for Unicode input, encoding limits and fixed CHAR retrieval. A new UTF8 case exposed silent truncation on all three engines. Complete and chunked reads now pass. Linux, sanitizers and FSS database integration remain unverified.

The previous 519-case suite added six direct DLL tests for diagnostic lengths, optional outputs, repeated reads, legacy SQLErrorW and UTF8 engine messages. All passed on every engine. Linux and sanitizer validation remain pending.

The previous 513-case suite added 13 tests since [PR #67](https://github.com/jabrugger/firebird-odbc-driver/pull/67). All passed on the three engines. The new tests cover SQL catalog arguments, database creation through Firebird provider parameters and SQLPutData fragments. Ordinary parameter arrays are supported. A batch containing data-at-execution markers returns HYC00 before writing rows.

The previous 500-case suite added 13 regressions since [PR #66](https://github.com/jabrugger/firebird-odbc-driver/pull/66). All 13 passed on every engine. Coverage includes bounded connection strings, password handling, saved file DSNs, numeric conversion and fetch status per row.

**Reconnection change.** Pass literal passwords separately when reusing a completed string or saved file DSN. The driver omits the password from these outputs.

Only seven cases requiring Firebird 4+ skip on 3. Of the prior 143 common skips, 118 now pass by the same name, 22 were replaced or consolidated and three assumed a nonexistent extension.

[Compatibility matrix and limitations](Compatibility) | [Per-case evidence](https://github.com/jabrugger/firebird-odbc-driver/blob/bb2381bed070a7cd47321d7c28d5e0ce42877ca9/audit/2026-12-20/firebird-matrix-statement-text.json) | [Earlier PR #64](https://github.com/jabrugger/firebird-odbc-driver/pull/64) | [PR #65](https://github.com/jabrugger/firebird-odbc-driver/pull/65)

## Audit and priorities

- [ODBC audit and test evidence](https://github.com/jabrugger/firebird-odbc-driver/pull/53)
- [Remediation plan and community changes](https://github.com/jabrugger/firebird-odbc-driver/issues/63)

The ODBC specification is the primary reference. Where it leaves behavior open, compare with Microsoft ODBC Driver for SQL Server and document any engine-specific differences.
