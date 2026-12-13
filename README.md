# P8 · Bastionado de MariaDB

Instalación, bastionado y puesta en producción segura de **MariaDB 11.8**, en versión **nativa** (Debian 13) y **dockerizada** (Docker Compose).

📖 **Web con toda la práctica explicada:** https://lkyjovska.github.io/p8-bastionado-mariadb/

Práctica de 2.º ASIR (Redes) · S&S · IES Politécnico Jesús Marín · Lenka Kyjovska · diciembre de 2026

## Qué se hizo

| Punto | Tema |
|---|---|
| 1–2 | Definiciones (bastionado, seguridad lógica) y estudio de MariaDB |
| 3 | Base de datos `dbCibertools` (DDL, DML y DCL) |
| 4 | Instalación nativa en leia y script `instalacion_nativa.sh` |
| 5–6 | MariaDB en Docker Compose (devops), arranque y parada |
| 7 | Clientes: `~/.my.cnf` y DBeaver |
| 8 | Parametrización (`99-bastionado.cnf`) y control de acceso por IP con ed25519 |
| 9 | TLS obligatorio con CA propia |
| 10 | Roles (RBAC), vistas, RLS simulada y auditoría con `server_audit` |
| 11 | Índices, EXPLAIN, sysbench y tuning |
| 12 | Triggers y script en Python |
| 13 | Copias cifradas con GPG a un VPS, automatizadas con Python y systemd, y Duplicati |

## Laboratorio

| Equipo | Papel | IP |
|---|---|---|
| PC Windows | Administración, DBeaver, claves de las CA | 10.10.10.1 |
| leia | MariaDB nativa | 10.10.10.10:3307 |
| devops | MariaDB en Docker | 10.10.10.30:3307 |
| sauron | VPS con las copias cifradas | — |

## Contenido del repositorio

```
docs/        páginas de la web (MkDocs Material)
diagramas/   diagramas Mermaid originales (.mmd)
mkdocs.yml   configuración de la web
```

Para verla en local: `pip install mkdocs-material` y `mkdocs serve`.

> Las contraseñas, claves privadas y secretos del laboratorio **no** se publican.
