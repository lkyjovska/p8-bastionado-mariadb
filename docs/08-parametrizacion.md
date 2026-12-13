# Punto 8 · Parametrización y control de acceso

## Un fichero propio: `99-bastionado.cnf`

Los ficheros de `/etc/mysql/mariadb.conf.d/` se leen en **orden alfabético** y gana el último. Así:

- toda la seguridad está en un solo sitio;
- las actualizaciones de Debian no lo pisan (el `50-server.cnf` no se toca).

```mermaid
flowchart LR
    F["99-bastionado.cnf"] --> P8["Punto 8 · Red y límites<br/>bind_address · port=3307<br/>skip_name_resolve<br/>max_connections=60<br/>max_user_connections=20<br/>max_connect_errors=10<br/>timeouts"]
    F --> P8b["Punto 8 · Autenticación<br/>plugin_load_add = auth_ed25519"]
    F --> P9["Punto 9 · TLS<br/>ssl_ca · ssl_cert · ssl_key<br/>require_secure_transport=ON<br/>tls_version=TLSv1.2,TLSv1.3"]
    F --> P10["Punto 10 · Auditoría<br/>log_error · log_warnings=4<br/>server_audit=FORCE_PLUS_PERMANENT<br/>events=CONNECT,QUERY_DDL,QUERY_DCL,TABLE"]
    F --> P11["Punto 11 · Memoria<br/>innodb_buffer_pool_size=1G<br/>innodb_log_buffer_size=32M<br/>sort / join_buffer_size=2M"]
```

| Parámetro | Antes | Después | Para qué |
|---|---|---|---|
| `bind_address` | 127.0.0.1 | 127.0.0.1,10.10.10.10 | Nunca el Wi-Fi |
| `port` | 3306 | 3307 | Esquivar escaneos automáticos |
| `skip_name_resolve` | OFF | ON | Sin DNS: rápido y sin suplantación |
| `max_connections` | 151 | 60 | No agotar la RAM |
| `max_user_connections` | 0 | 20 | Nadie acapara el servidor |
| `max_connect_errors` | 100 | 10 | Bloquea la IP tras 10 fallos |
| `connect_timeout` | 10 | 5 | Tiempo para autenticarse |
| `wait_timeout` / `interactive_timeout` | 8 h | 600 / 900 s | Libera conexiones quietas |
| `idle_transaction_timeout` | 0 | 120 | Corta transacciones abandonadas |

!!! example "Analogía"
    Un aparcamiento donde se puede dejar el coche 8 horas sin hacer nada se llena aunque nadie lo use. Con un límite corto, las plazas se liberan solas.

## Control de acceso (el `pg_hba.conf` de MariaDB)

En MariaDB no hay fichero: **cada cuenta lleva el origen y el método**: `'usuario'@'host'` + plugin.

- Plugin **ed25519** (equivale a scram-sha-256): la contraseña no viaja por la red.
- `frodo@10.10.10.1`: solo puede entrar desde el PC Windows.

## Qué comprueba MariaDB al conectarse

```mermaid
flowchart TB
    A(["Cliente conecta a 10.10.10.10:3307"]) --> B["1 · ¿Escucha en esa IP y puerto?<br/>bind_address · port"]
    B -- sí --> C["2 · ¿Esta IP lleva 10 fallos?<br/>max_connect_errors"]
    C -- no --> D["3 · ¿Existe la cuenta 'usuario'@'IP'?<br/>(equivale a pg_hba.conf)"]
    D -- sí --> E["4 · ¿La conexión va cifrada?<br/>require_secure_transport"]
    E -- sí --> F["5 · ¿Contraseña correcta?<br/>plugin ed25519"]
    F -- sí --> G["6 · ¿Hay plazas libres?<br/>max_connections · max_user_connections"]
    G -- sí --> H(["DENTRO con su rol por defecto:<br/>solo ve lo que permiten sus GRANT"])
    H --> I["Si se queda quieta, se cierra sola<br/>wait_timeout · idle_transaction_timeout"]
    B -- no --> X1["Sin respuesta"]
    C -- sí --> X2["IP bloqueada"]
    D -- no --> X3["ERROR 1130<br/>no pide ni la contraseña"]
    E -- no --> X4["Rechazada: conexión insegura"]
    F -- no --> X5["ERROR 1045<br/>queda en server_audit.log"]
    G -- no --> X6["Too many connections"]
    classDef mal fill:#fde2e2,stroke:#c0392b,color:#7b1d1d
    classDef bien fill:#dff3e4,stroke:#2e7d32,color:#1b4d20
    class X1,X2,X3,X4,X5,X6 mal
    class H bien
```

| Error | Significa |
|---|---|
| **1130** | No existe cuenta para esa IP: rechaza **antes** de pedir contraseña |
| **1045** | Contraseña incorrecta |
