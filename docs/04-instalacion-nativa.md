# Punto 4 · Instalación nativa en leia

## Pasos

1. Subir la RAM de la VM de 1 a 4 GB.
2. `apt update && apt upgrade` y reiniciar (kernel nuevo). **No se monta la base sobre un sistema sin parchear.**
3. Instalar `mariadb-server` del **repositorio de Debian**: versión 11.8 LTS con los parches del equipo de seguridad de Debian.
4. Comprobar:

```bash
# En leia
systemctl status mariadb        # enabled y active
sudo ss -tlnp | grep mariadb    # IP y puerto de escucha
sudo ss -xlnp | grep mysqld     # socket Unix
sudo journalctl -u mariadb -b   # log de arranque
```

## Estado inicial de root

En Debian, root **ya** entra por **unix_socket**: solo si eres root en Linux (`sudo mariadb`). Tiene una contraseña `invalid` y solo existe en localhost.

!!! example "Analogía"
    Es como una puerta que solo se abre con tu huella: no hay ninguna llave que se pueda copiar o robar.

Se ejecuta igualmente `mariadb-secure-installation` (quita usuarios anónimos, root remoto y la base `test`) y se compara el antes y el después.

## El script `instalacion_nativa.sh`

Toda la instalación queda automatizada en **11 pasos**:

- **Idempotente**: se puede ejecutar varias veces sin romper nada.
- `set -euo pipefail`: se para ante cualquier error.
- Comprueba que se ejecuta con `sudo`.
- Deja un registro en `/var/log/p8_instalacion_nativa.log`.
