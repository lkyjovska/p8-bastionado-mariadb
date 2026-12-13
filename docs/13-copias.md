# Punto 13 · Copias de seguridad

!!! example "Analogía"
    Fotocopiar los papeles importantes, meterlos en una caja fuerte y guardarla en casa de un familiar en otra ciudad.

## Conceptos

- **Copia lógica** (`mariadb-dump`): órdenes SQL, portable entre versiones. **Física** (mariabackup): ficheros de `/var/lib/mysql`, más rápida en bases enormes.
- **RPO**: lo máximo que se puede perder. Copia diaria → un día.
- **Regla 3-2-1**: 3 copias, 2 soportes, 1 fuera → la base, `~/copias` y sauron.

## Qué se hizo

| Apartado | Qué |
|---|---|
| a) Dump + compresión | `mariadb-dump` con el usuario `copiador` (solo lectura) + `pigz` |
| b) Cifrado y envío | **GPG** con llave pública + **SFTP** a sauron |
| c) 7-Zip | AES-256; `-mhe=on` oculta hasta los nombres |
| d) OpenSSL | AES-256 + PBKDF2 con contraseña |
| e) Python | `backup.py` y `restaura.py` |
| f) Automatizar | `ssh` remoto y **systemd timers** (leia 03:00, devops 03:30) |
| Extra | **Duplicati** en Docker en devops, 04:00 |

```mermaid
flowchart LR
    subgraph BK1["backup.py · 1 a 4"]
        direction TB
        T(["systemd timer<br/>leia 03:00 · devops 03:30"]) --> P0["1 · Comprobaciones<br/>herramientas y .my_backup.cnf en 600"]
        P0 --> P1["2 · mariadb-dump (copiador)<br/>| pigz (todos los núcleos)"]
        P1 --> P2["3 · pigz -t<br/>¿está bien el .gz?"]
        P2 --> P3["4 · gpg con llave PÚBLICA<br/>shred de la copia sin cifrar"]
    end
    subgraph BK2["backup.py · 5 a 7"]
        direction TB
        P4["5 · Huella SHA-256"] --> P5["6 · SFTP al buzón de sauron<br/>comprueba el tamaño"]
        P5 --> P6["7 · Retención: borra lo de<br/>más de 7 días · backup.log"]
    end
    subgraph RS["restaura.py"]
        direction TB
        R1["Baja la copia de sauron"] --> R2["Comprueba la SHA-256"]
        R2 --> R3["Descifra con la llave privada<br/>(frase de paso)"]
        R3 --> R4["Restaura en dbCibertools_restaurada<br/>producción: --sustituir + 'SI'"]
    end
    P3 --> P4
    P6 -.-> R1
```

**¿Por qué GPG?** Cifra con la llave **pública**: el script no necesita ninguna contraseña. Si alguien entra en el servidor, no encuentra nada que le sirva para leer las copias.

**¿Por qué systemd y no cron?** Guarda la salida en el journal, enseña la próxima ejecución y recupera las copias perdidas si la máquina estaba apagada.

## Los buzones de sauron

Cada máquina tiene su buzón: sin contraseña ni shell (solo llave), `ForceCommand internal-sftp`, `ChrootDirectory` y sin reenvío de puertos. No ve el buzón de la otra.

## Tipos de copia

```mermaid
flowchart TB
    subgraph TOT["TOTAL: todo, cada vez"]
        direction LR
        T1["Lunes<br/>TODO"] --> T2["Martes<br/>TODO"] --> T3["Miércoles<br/>TODO"]
    end
    subgraph INC["INCREMENTAL: lo cambiado desde la ÚLTIMA copia"]
        direction LR
        I1["Lunes<br/>TODO"] --> I2["Martes<br/>cambios desde el lunes"] --> I3["Miércoles<br/>cambios desde el martes"]
    end
    subgraph DIF["DIFERENCIAL: lo cambiado desde la última TOTAL"]
        direction LR
        D1["Lunes<br/>TODO"] --> D2["Martes<br/>cambios desde el lunes"] --> D3["Miércoles<br/>cambios desde el LUNES"]
    end
    TOT ~~~ INC ~~~ DIF
```

| Tipo | Para restaurar hace falta |
|---|---|
| Total | Una copia |
| Incremental | La total + **todas** las incrementales |
| Diferencial | La total + la última diferencial |

!!! success "Lo más importante"
    Todas las copias se han **restaurado** en una base aparte y las huellas SHA-256 coinciden: funcionan.
