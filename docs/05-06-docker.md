# Puntos 5 y 6 · MariaDB en Docker (devops)

## Antes: quitar Docker de leia

Un servidor de base de datos debe tener **un único trabajo**. Un demonio Docker sin uso es superficie de ataque.

## El despliegue en devops

- Paquetes de Debian `docker.io` y `docker-compose`.
- El usuario **no** entra en el grupo `docker`: estar en él equivale a ser root. Siempre `sudo`.
- Carpeta `~/mariadb-docker` con `conf/`, `secrets/`, `initdb/`, `ssl/` y el `docker-compose.yaml`.

```mermaid
flowchart TB
    Y["docker-compose.yaml<br/>la receta"] -- "docker compose up -d" --> M
    C["conf/99-bastionado.cnf<br/>mismo bastionado que leia"] -- "solo lectura (:ro)" --> M
    I["initdb/01-usuarios.sql<br/>crea frodo"] -- ":ro" --> M
    SS["ssl/<br/>certificados de devops"] -- ":ro" --> M
    S["secrets/ (600)<br/>contraseña root aleatoria"] -- "/run/secrets/..." --> M
    M["CONTENEDOR mariadb-devops · mariadb:11.8<br/>root solo localhost · mem_limit · cpus · pids_limit<br/>no-new-privileges · healthcheck cada 30 s"]
    M <--> VOL[("volumen mariadb_data<br/>/var/lib/mysql · LOS DATOS")]
    M -- "publicado solo en 10.10.10.30:3307<br/>red red-mariadb (br-mariadb)" --> OUT(["DBeaver / clientes"])
    classDef ct fill:#e3eefc,stroke:#1f5fa8
    class M ct
```

| Línea del yaml | Para qué |
|---|---|
| `image: mariadb:11.8` | Versión fija, la misma que leia |
| `restart: unless-stopped` | Si se cae, arranca solo |
| `ports: "10.10.10.30:3307:3306"` | Solo en la red de servicio |
| `secrets` + `MARIADB_ROOT_PASSWORD_FILE` | La contraseña de root no está en el yaml |
| `MARIADB_ROOT_HOST: localhost` | root solo desde dentro |
| `volumes: mariadb_data` | Los datos sobreviven al contenedor |
| montajes `:ro` | Configuración y certificados en solo lectura |
| `mem_limit`, `cpus`, `pids_limit` | No acapara la máquina |
| `no-new-privileges` | Nadie dentro gana permisos |
| `healthcheck` | Cada 30 s comprueba que responde |

!!! example "Analogía"
    Docker es una caravana con la cocina ya montada: si se estropea, traes otra igual, y la despensa (el volumen con los datos) se queda donde estaba.

## Punto 6 · Arranque y parada

```bash
# En leia
sudo systemctl stop mariadb  && sudo ss -tlnp | grep 3307   # nada: puerto cerrado
sudo systemctl start mariadb && sudo ss -tlnp | grep 3307   # escucha otra vez
```

| Orden en devops | Qué pasa | Televisor |
|---|---|---|
| `docker compose stop` | Para; el puerto se cierra | Apagar con el mando |
| `docker compose start` | Arranca el mismo | Encender |
| `docker compose down` | Para y borra contenedor y red | Desenchufar y guardar |
| `docker compose up -d` | Crea uno nuevo desde el yaml | Traer uno nuevo |

!!! success "Prueba clave"
    Tras `down` + `up` **los datos siguen**, porque viven en el volumen.
