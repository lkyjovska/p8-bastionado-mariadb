# Equivalencias PostgreSQL → MariaDB

| PostgreSQL (enunciado) | MariaDB (práctica) |
|---|---|
| `postgresql.conf` | `99-bastionado.cnf` |
| `listen_addresses` / `port` | `bind_address` / `port` |
| `authentication_timeout` | `connect_timeout` |
| `idle_in_transaction_session_timeout` | `idle_transaction_timeout` |
| `pg_hba.conf` | Cuentas `'usuario'@'host'` + plugin |
| scram-sha-256 / peer | ed25519 / unix_socket |
| `ssl = on` | `ssl_*` + `require_secure_transport` |
| psql + `.pgpass` | mariadb + `~/.my.cnf` |
| pgAdmin | DBeaver |
| `VALID UNTIL` / `CONNECTION LIMIT` | `PASSWORD EXPIRE INTERVAL` / `MAX_USER_CONNECTIONS` |
| `CREATE POLICY` (RLS) | Vista `v_mis_informes` |
| pgaudit | server_audit |
| pgbench | sysbench |
| `VACUUM FULL` | `OPTIMIZE TABLE` |
| `shared_buffers` / `work_mem` | `innodb_buffer_pool_size` / `sort_buffer_size` |
| PL/pgSQL | Triggers en SQL/PSM |
| psycopg3 | MySQLdb |
| `pg_dump` / `pg_restore` | `mariadb-dump` / `mariadb < fichero.sql` |
