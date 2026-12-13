# Punto 11 · Optimización y tuning

## Índices

Un índice es una copia ordenada de una columna, como el índice de un libro (en InnoDB, un árbol B+). Acelera las lecturas, pero ocupa espacio y frena un poco las escrituras.

Con el índice `idx_pad` en `sbtest1`: de `type ALL` (100 000 filas leídas) a `type range` (0).

| Orden | Qué hace |
|---|---|
| `EXPLAIN SELECT …` | Dice **cómo** haría la consulta, sin ejecutarla |
| `ANALYZE SELECT …` | La ejecuta y da las filas reales (`r_rows`) |
| `OPTIMIZE TABLE` | Reconstruye y libera espacio (= `VACUUM FULL`) |
| `ANALYZE TABLE` | Actualiza estadísticas (= `ANALYZE`) |

## ¿Cuánto cuesta la seguridad?

Pruebas con **sysbench** (= pgbench) en una base aparte, `dbprueba`:

| Medida | Sin | Con | Pérdida |
|---|---|---|---|
| Auditoría | 1487 TPS | 1450 TPS | ≈ 2,5 % |
| TLS | 0,624 s | 0,637 s | ≈ 2 % |

**Conclusión:** la seguridad cuesta muy poco.

## Tuning

| Ajuste | Valor | Fichero |
|---|---|---|
| `vm.swappiness` | 10 | `/etc/sysctl.d/99-mariadb.conf` |
| `vm.overcommit_memory` | 2 | `/etc/sysctl.d/99-mariadb.conf` |
| `LimitNOFILE` | 65535 | `/etc/systemd/system/mariadb.service.d/limites.conf` |
| `innodb_buffer_pool_size` | 1G (25 % de la RAM) | `99-bastionado.cnf` |
| `innodb_log_buffer_size` | 32M | `99-bastionado.cnf` |
| `sort_buffer_size` / `join_buffer_size` | 2M | `99-bastionado.cnf` |

Sin huge pages: en una VM de 4 GB quitarían margen al sistema.
