# Firebird ODBC driver

## Compatibility testing

[Fork master](https://github.com/jabrugger/firebird-odbc-driver/commit/be85aef05e426c82398265cda13dbf114e90ed6c) includes the full draft chain through #70 and the connection reset changes. The integration suite ran on Windows x64 with one Release DLL, fresh UTF8 databases and isolated login tests.

| Firebird | Passed | Skipped | Failed |
| --- | ---: | ---: | ---: |
| 3.0.14 | 543 | 7 | 0 |
| 4.0.7 | 550 | 0 | 0 |
| 5.0.4 | 550 | 0 | 0 |

The 550-case suite retains all previous passes. Five new cases cover binding lists, transaction ownership and SQLGetTypeInfo across ODBC versions. The run includes cleanup of schema identifiers and disabled statement reset code. [Metadata PR #323](https://github.com/FirebirdSQL/firebird-odbc-driver/pull/323) and [storage PR #324](https://github.com/FirebirdSQL/firebird-odbc-driver/pull/324) passed focused checks on each engine.

The previous 545-case suite added 18 cases. The [savepoint patch](https://github.com/FirebirdSQL/firebird-odbc-driver/pull/322) was also validated independently against current upstream master. Two regressions failed before the fix and all three focused tests passed after it on each engine.

Active tracking excludes issues confined to the legacy 2.x driver. Historical reports qualify only after reproduction with current driver source.

The previous 527-case suite added eight tests for Unicode input, encoding limits and fixed CHAR retrieval. A new UTF8 case exposed silent truncation on all three engines. Complete and chunked reads now pass. Linux, sanitizers and FSS database integration remain unverified.

The previous 519-case suite added six direct DLL tests for diagnostic lengths, optional outputs, repeated reads, legacy SQLErrorW and UTF8 engine messages. All passed on every engine. Linux and sanitizer validation remain pending.

The previous 513-case suite added 13 tests since [PR #67](https://github.com/jabrugger/firebird-odbc-driver/pull/67). All passed on the three engines. The new tests cover SQL catalog arguments, database creation through Firebird provider parameters and SQLPutData fragments. Ordinary parameter arrays are supported. A batch containing data-at-execution markers returns HYC00 before writing rows.

The previous 500-case suite added 13 regressions since [PR #66](https://github.com/jabrugger/firebird-odbc-driver/pull/66). All 13 passed on every engine. Coverage includes bounded connection strings, password handling, saved file DSNs, numeric conversion and fetch status per row.

**Reconnection change.** Pass literal passwords separately when reusing a completed string or saved file DSN. The driver omits the password from these outputs.

Only seven cases requiring Firebird 4+ skip on 3. Of the prior 143 common skips, 118 now pass by the same name, 22 were replaced or consolidated and three assumed a nonexistent extension.

[Compatibility matrix and limitations](Compatibility) | [Per-case evidence](https://github.com/jabrugger/firebird-odbc-driver/blob/be85aef05e426c82398265cda13dbf114e90ed6c/audit/2026-12-20/firebird-matrix-typeinfo-lists.json) | [Earlier PR #64](https://github.com/jabrugger/firebird-odbc-driver/pull/64) | [PR #65](https://github.com/jabrugger/firebird-odbc-driver/pull/65)

## Audit and priorities

- [ODBC audit and test evidence](https://github.com/jabrugger/firebird-odbc-driver/pull/53)
- [Remediation plan and community changes](https://github.com/jabrugger/firebird-odbc-driver/issues/63)

The ODBC specification is the primary reference. Where it leaves behavior open, compare with Microsoft ODBC Driver for SQL Server and document any engine-specific differences.
