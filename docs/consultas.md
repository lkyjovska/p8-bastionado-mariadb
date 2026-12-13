# Cómo consultar la base de datos

## Conectarse

| Desde | Orden |
|---|---|
| leia, como root | `sudo mariadb` |
| leia, como sam | `mariadb dbCibertools` |
| leia, otro usuario | `mariadb -u legolas -p` |
| En remoto | `mariadb -h 10.10.10.10 -P 3307 -u frodo -p` |
| devops | `sudo docker exec -it mariadb-devops sh -c 'mariadb -uroot -p"$(cat /run/secrets/mariadb_root_password)"'` |
| Windows | DBeaver: 10.10.10.10, 3307, frodo, `verify-full` |

!!! info "localhost frente a 127.0.0.1"
    Con `localhost` el cliente usa el **socket Unix**; con `127.0.0.1` usa **TCP**, y por TCP se exige TLS.

## Datos

```sql
SHOW DATABASES;
USE dbCibertools;
SHOW TABLES;
SELECT * FROM herramientas;
DESCRIBE herramientas;
SHOW CREATE TABLE herramientas;
```

## Configuración

```sql
SHOW VARIABLES WHERE Variable_name IN ('bind_address','port','max_connections');
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
```

## Usuarios y permisos

```sql
SELECT User, Host, plugin FROM mysql.user;
SHOW CREATE USER 'frodo'@'10.10.10.1';   -- la definición real
SHOW GRANTS FOR 'legolas'@'localhost';
SELECT CURRENT_USER(), CURRENT_ROLE();
```

## TLS

```sql
SHOW SESSION STATUS LIKE 'Ssl%';
SHOW VARIABLES LIKE 'require_secure_transport';
```

## Rendimiento, triggers y sesiones

```sql
EXPLAIN SELECT ...;
ANALYZE SELECT ...;
SHOW TRIGGERS FROM dbCibertools;
SELECT * FROM information_schema.PROCESSLIST;
SELECT * FROM information_schema.INNODB_TRX;
```

## El servicio

```bash
# En leia
systemctl status mariadb
sudo ss -tlnp | grep 3307
systemctl list-timers | grep backup

# En devops
sudo docker compose ps
```
