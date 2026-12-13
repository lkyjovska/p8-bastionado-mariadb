# El entorno

## La red de leia

leia tiene **dos tarjetas de red** con trabajos distintos:

| Interfaz | Red VMware | IP | Uso |
|---|---|---|---|
| ens33 | VMnet1 (puente con el Wi-Fi) | DHCP | Salir a Internet: `apt` |
| ens37 | VMnet2 (solo host) | 10.10.10.10/24 fija | SSH, MariaDB, DBeaver |

```mermaid
flowchart TB
    INT(("Internet"))
    WIFI["Wi-Fi de casa o del aula<br/>(cambia: DHCP)"]
    subgraph VM["leia"]
        E33["ens33 · VMnet1 puente<br/>IP por DHCP<br/>solo para apt / actualizaciones"]
        E37["ens37 · VMnet2 solo host<br/>10.10.10.10/24 fija<br/>SSH · MariaDB · DBeaver"]
        DB[("MariaDB<br/>bind_address = 127.0.0.1,10.10.10.10<br/>port = 3307")]
    end
    HOST["PC Windows · 10.10.10.1"]
    INT --- WIFI --- E33
    HOST --- E37 --- DB
    E33 -. "NUNCA escucha aquí" .- DB
```

!!! example "Analogía"
    ens33 es la puerta a la calle: cambia según el barrio (casa o aula). La red solo host es un pasillo interno de la casa: siempre igual, aunque el portátil cambie de sitio.

**¿Por qué?** Un servidor de base de datos necesita una IP **fija**: si `bind_address` apuntara a una IP de DHCP que cambia, MariaDB no arrancaría. Y así la base **nunca** queda expuesta en el Wi-Fi.

## Los usuarios

Hay dos tipos que no hay que confundir: los del **sistema operativo** (la llave del edificio) y los de **MariaDB** (el carné de la biblioteca). Tener uno no da el otro.

| Usuario | Dónde | Para qué |
|---|---|---|
| `lenka` | Linux | Entrar por SSH |
| `root@localhost` | MariaDB | Administrador; solo con `sudo mariadb` (unix_socket) |
| `frodo@10.10.10.1` | MariaDB | Solo desde el PC Windows, con ed25519 y TLS |
| `sam@localhost` | MariaDB | Usuario local con `~/.my.cnf` |
| `legolas` · `aragorn` · `gandalf` | MariaDB | Roles de lectura, lectura/escritura y admin |
| `monitor` · `bench` · `copiador` | MariaDB | Python, pruebas de carga y copias |
| `replicador@10.10.10.30` | MariaDB | Permiso de replicación, solo con TLS |
| `vista_owner` | MariaDB | Dueña de las vistas; cuenta **bloqueada** |
| `copias_leia` · `copias_devops` | sauron | Buzones: solo SFTP, solo con llave |

!!! warning "Contraseñas"
    Las contraseñas de laboratorio no se publican en este repositorio.
