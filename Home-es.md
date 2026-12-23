[English](Home) | **Español**

# Driver ODBC de Firebird

Fork comunitario del driver ODBC de Firebird, mantenido por Jorge Andrés Brugger. No es un release oficial de la Firebird Foundation. El driver es obra de muchas personas: ver [CREDITS.es.md](https://github.com/jabrugger/firebird-odbc-driver/blob/master/CREDITS.es.md).

## Estado

La versión **4.0.0-rc1** está preparada y en prueba. **Todavía no se publicó.** Conserva el nombre del driver, así que se instala encima de las versiones 3.0 y 3.5 y los DSN existentes siguen funcionando.

- [Notas de la versión 4.0.0-rc1](https://github.com/jabrugger/firebird-odbc-driver/blob/master/docs/releases/v4.0.0-rc1.es.md): qué cambia, qué puede afectar tu aplicación y las limitaciones conocidas.
- [Issues abiertos](https://github.com/jabrugger/firebird-odbc-driver/issues)
- [Registro de auditoría](https://github.com/jabrugger/firebird-odbc-driver/blob/master/docs/audit/README.es.md)

## Compatibilidad

Firebird 3.0 o posterior. Última corrida en Windows x64, en el commit [c444ef0](https://github.com/jabrugger/firebird-odbc-driver/commit/c444ef0):

| Firebird | Aprobados | Omitidos | Fallidos |
| --- | ---: | ---: | ---: |
| 3.0.14 | 671 | 7 | 0 |
| 4.0.7 | 678 | 0 | 0 |
| 5.0.4 | 678 | 0 | 0 |

Los siete casos omitidos requieren Firebird 4 o posterior. La CI además compila y prueba en Windows y Linux, incluidos AddressSanitizer y UndefinedBehaviorSanitizer en Linux.

[Historial de compatibilidad](Compatibility-es)

## Referencia

La referencia principal es la especificación ODBC. Donde deja el comportamiento abierto, se compara con Microsoft ODBC Driver for SQL Server y se documentan las diferencias propias del motor.
