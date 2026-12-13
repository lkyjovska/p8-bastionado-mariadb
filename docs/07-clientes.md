# Punto 7 · Herramientas cliente

## Consola: `~/.my.cnf`

Es el equivalente de `.pgpass`: guarda las credenciales de **sam** para no escribirlas cada vez.

```bash
# En leia (sin sudo)
(umask 077; nano ~/.my.cnf)   # nace ya con permisos 600
mariadb dbCibertools
```

- **¿Por qué `umask 077`?** Para que el fichero nazca protegido. Con `chmod` después habría un instante en que cualquiera podría leerlo.
- **¿Por qué sin `sudo`?** Con `sudo` se usaría la configuración de root y entraría por unix_socket: la prueba no demostraría nada.
- Prueba negativa: `sudo -u nobody cat /home/lenka/.my.cnf` → permiso denegado.

## Gráfico: DBeaver

Instalado en Windows con criterios de seguridad: "solo para mí" (sin administrador), sin exclusión en Defender, sin IA, sin drivers comerciales y sin estadísticas de uso. Se conecta como **frodo** con TLS `verify-full`.
