# Dónde está cada fichero

```mermaid
flowchart LR
    subgraph ETC["/etc · configuración"]
        direction TB
        M1["mysql/mariadb.conf.d/99-bastionado.cnf<br/>TODO el bastionado (8-11)"]
        M2["mysql/ssl/<br/>certificados TLS (9)"]
        M3["network/interfaces.d/ens37<br/>IP fija (8)"]
        M4["sysctl.d/99-mariadb.conf<br/>swappiness · overcommit (11)"]
        M5["systemd/system/mariadb.service.d/limites.conf<br/>LimitNOFILE (11)"]
        M6["systemd/system/backup-dbcibertools.timer y .service<br/>copia 03:00 (13)"]
        M1 ~~~ M2 ~~~ M3 ~~~ M4 ~~~ M5 ~~~ M6
    end
    subgraph VAR["/var y /run · datos y logs"]
        direction TB
        V1[("lib/mysql/<br/>LOS DATOS")]
        V2["log/mysql/error.log (10)"]
        V3["log/mysql/server_audit.log (10)"]
        V4["/run/mysqld/mysqld.sock<br/>socket local"]
        V1 ~~~ V2 ~~~ V3 ~~~ V4
    end
    subgraph HOME["/home/lenka (~)"]
        direction TB
        H1[".my.cnf (sam) · 600 (7)"]
        H2[".my_monitor.cnf · 600 (12)"]
        H3[".my_backup.cnf · 600 (13)"]
        H4[".ssh/id_copias<br/>llave para sauron (13)"]
        H5["copias/ + backup.log (13)"]
        H6["P8_MariaDB/<br/>config · scripts · sql"]
        H1 ~~~ H2 ~~~ H3 ~~~ H4 ~~~ H5 ~~~ H6
    end
    ETC ~~~ VAR ~~~ HOME
```

## leia

| Fichero | Qué guarda | Punto |
|---|---|---|
| `/etc/network/interfaces.d/ens37` | IP fija | 8 |
| `/etc/mysql/mariadb.conf.d/99-bastionado.cnf` | **Todo el bastionado** | 8–11 |
| `/etc/mysql/ssl/` | Certificados TLS | 9 |
| `/etc/sysctl.d/99-mariadb.conf` | swappiness y overcommit | 11 |
| `/etc/systemd/system/mariadb.service.d/limites.conf` | LimitNOFILE | 11 |
| `/etc/systemd/system/backup-dbcibertools.{service,timer}` | Copia diaria | 13 |
| `/var/lib/mysql` | **Los datos** | 4 |
| `/var/log/mysql/error.log` | Errores y accesos denegados | 10 |
| `/var/log/mysql/server_audit.log` | Auditoría | 10 |
| `~/.my.cnf`, `~/.my_monitor.cnf`, `~/.my_backup.cnf` | Credenciales (600) | 7, 12, 13 |
| `~/copias/` | Copias locales y `backup.log` | 13 |

## devops

| Fichero | Qué guarda |
|---|---|
| `~/mariadb-docker/docker-compose.yaml` | Todo el despliegue |
| `~/mariadb-docker/conf/99-bastionado.cnf` | El mismo bastionado que leia |
| `~/mariadb-docker/secrets/` | Contraseña de root (600) |
| `~/mariadb-docker/initdb/01-usuarios.sql` | Crea frodo la primera vez |
| `~/mariadb-docker/ssl/` | Certificados de la CA de devops |
| Volumen `mariadb_data` | Los datos |
| `~/duplicati/` | Duplicati |

## sauron

| Fichero | Qué guarda |
|---|---|
| `/etc/ssh/sshd_config.d/50-copias.conf` | Buzones SFTP encerrados |
| `/srv/copias/leia`, `/srv/copias/devops` | Las copias cifradas |

## Cómo se aplica cada cambio

| Si cambias… | Se aplica con |
|---|---|
| `99-bastionado.cnf` | `sudo systemctl restart mariadb` |
| `/etc/sysctl.d/…` | `sudo sysctl --system` |
| `limites.conf` | `sudo systemctl daemon-reload && sudo systemctl restart mariadb` |
| `docker-compose.yaml` | `sudo docker compose up -d` |
