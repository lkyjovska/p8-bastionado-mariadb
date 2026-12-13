# P8 · Bastionado de MariaDB

Práctica de **2.º ASIR (Redes)** · asignatura **S&S** · IES Politécnico Jesús Marín · Lenka Kyjovska · diciembre de 2026

Esta web explica, de forma sencilla, cómo se ha **instalado, bastionado y puesto en producción** un servidor de base de datos **MariaDB 11.8**, en dos versiones:

- **leia**: MariaDB **nativa** en Debian 13.
- **devops**: MariaDB **en Docker Compose**.

El enunciado estaba pensado para PostgreSQL; cada requisito se ha traducido a su equivalente en MariaDB (ver [Equivalencias](equivalencias.md)).

!!! tip "La idea en una frase"
    Bastionar es como preparar una oficina: solo se abre la puerta que hace falta (red), cada empleado tiene una tarjeta que abre solo sus despachos (usuarios y roles), las conversaciones van en sobre cerrado (TLS), hay cámaras grabando (auditoría) y una copia de los papeles en una caja fuerte en otra ciudad (copias de seguridad).

## El laboratorio

```mermaid
flowchart TB
    subgraph WIN["PC Windows · 10.10.10.1"]
        direction LR
        DBV["DBeaver<br/>frodo · TLS verify-full"]
        PS["PowerShell<br/>ssh · scp"]
        CA["P8_CA<br/>claves de las CA"]
    end
    subgraph LEIA["leia · 10.10.10.10:3307 · NATIVA"]
        direction TB
        L1["99-bastionado.cnf"]
        L2[("dbCibertools")]
        L3["backup.py<br/>timer 03:00"]
    end
    subgraph DEV["devops · 10.10.10.30:3307 · DOCKER"]
        direction TB
        D1["docker-compose.yaml"]
        D2[("dbCibertools")]
        D3["backup.py 03:30<br/>Duplicati 04:00"]
    end
    subgraph SAU["sauron · VPS OVH (Varsovia)"]
        direction LR
        S1["buzón copias_leia<br/>solo SFTP · chroot"]
        S2["buzón copias_devops<br/>solo SFTP · chroot"]
    end
    WIN -- "SSH 22 · MariaDB 3307 con TLS 1.3" --> LEIA
    WIN -- "SSH 22 · MariaDB 3307 con TLS 1.3" --> DEV
    L3 -- "SFTP · copia cifrada GPG" --> S1
    D3 -- "SFTP · copia cifrada GPG" --> S2
```

| Equipo | Qué hace | IP |
|---|---|---|
| PC Windows | VMware, PowerShell, DBeaver y las claves de las CA | 10.10.10.1 |
| **leia** | MariaDB 11.8 nativa | 10.10.10.10 · puerto 3307 |
| **devops** | MariaDB 11.8 en Docker Compose | 10.10.10.30 · puerto 3307 |
| **sauron** | VPS donde se guardan las copias cifradas | — |

## Los 13 puntos

| Punto | Tema | Máquina |
|---|---|---|
| [1 y 2](01-02-teoria.md) | Definiciones y estudio de MariaDB | — |
| [3](03-dbcibertools.md) | Base de datos dbCibertools (DDL, DML, DCL) | ambas |
| [4](04-instalacion-nativa.md) | Instalación nativa y script | leia |
| [5 y 6](05-06-docker.md) | Docker Compose, arranque y parada | devops |
| [7](07-clientes.md) | Clientes: consola y DBeaver | ambas |
| [8](08-parametrizacion.md) | Parametrización y control de acceso | ambas |
| [9](09-tls.md) | TLS obligatorio | ambas |
| [10](10-seguridad.md) | Roles, vistas, RLS y auditoría | leia |
| [11](11-optimizacion.md) | Índices, pruebas de carga y tuning | leia |
| [12](12-triggers-python.md) | Triggers y Python | leia |
| [13](13-copias.md) | Copias de seguridad | ambas |

Además: [dónde está cada fichero](ficheros.md), [cómo consultar la base de datos](consultas.md) y [preguntas frecuentes](preguntas.md).
