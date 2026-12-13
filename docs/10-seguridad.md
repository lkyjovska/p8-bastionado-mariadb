# Punto 10 · Roles, vistas, RLS y auditoría

## RBAC: roles

Los permisos se dan al **rol** (la tarjeta) y el rol se entrega a la persona. Si llega otro lector, basta con darle el rol.

```mermaid
flowchart LR
    LEG["legolas<br/>caduca 90 d · 2 sesiones"] --> RO
    FRO["frodo@10.10.10.1<br/>caduca 180 d · 3 sesiones"] --> RO
    ARA["aragorn<br/>caduca 90 d · 3 sesiones"] --> RW
    GAN["gandalf<br/>caduca 30 d · 2 sesiones"] --> AD
    RO["app_readonly<br/>SELECT en herramientas,<br/>categorias y vista pública"]
    RW["app_readwrite<br/>= readonly<br/>+ INSERT / UPDATE / DELETE<br/>+ SELECT, INSERT en informes"]
    AD["app_admin<br/>= readwrite<br/>+ ALL sobre dbCibertools.*"]
    RO --> VP["v_informes_publicos<br/>sin email ni hash"]
    RO -. "frodo y sam" .-> VM["v_mis_informes<br/>solo SUS filas (simula RLS)"]
    classDef rol fill:#e3eefc,stroke:#1f5fa8
    classDef vis fill:#fff4d6,stroke:#b7860b
    class RO,RW,AD rol
    class VP,VM vis
```

| Requisito (PostgreSQL) | En MariaDB |
|---|---|
| `VALID UNTIL` | `PASSWORD EXPIRE INTERVAL n DAY` |
| `CONNECTION LIMIT` | `WITH MAX_USER_CONNECTIONS n` |
| `REPLICATION` | `replicador@10.10.10.30` con `REQUIRE SSL` |
| `security_barrier` | Vistas `SQL SECURITY DEFINER` con dueño bloqueado |
| RLS (`CREATE POLICY`) | Vista `v_mis_informes` |

gandalf caduca a los 30 días: **más privilegios, más rotación**.

## Vistas y RLS

- `v_informes_publicos`: enseña los informes **sin** email ni hash.
- `v_mis_informes`: cada usuario ve **solo sus filas** (filtra por el usuario conectado). frodo ve 2 de los 5 informes.

## Auditoría con `server_audit`

!!! example "Analogía"
    Son las cámaras de seguridad de la oficina: quién entra, quién falla la contraseña, quién cambia permisos y quién mira el archivo de informes.

```ini
plugin_load_add      = server_audit
server_audit         = FORCE_PLUS_PERMANENT
server_audit_logging = ON
server_audit_events  = CONNECT,QUERY_DDL,QUERY_DCL,TABLE
server_audit_file_path = /var/log/mysql/server_audit.log
```

| Evento | Registra |
|---|---|
| `CONNECT` | Entradas, salidas e **intentos fallidos** |
| `QUERY_DDL` | Crear o borrar tablas |
| `QUERY_DCL` | `GRANT`, `REVOKE`, usuarios |
| `TABLE` | Qué tablas toca cada consulta |

`FORCE_PLUS_PERMANENT`: nadie puede apagar la auditoría en caliente, ni siquiera un intruso con privilegios.

```bash
# En leia: buscar los eventos
sudo grep FAILED_CONNECT /var/log/mysql/server_audit.log
sudo grep -E "GRANT|REVOKE" /var/log/mysql/server_audit.log
sudo grep -i "access denied" /var/log/mysql/error.log
```
