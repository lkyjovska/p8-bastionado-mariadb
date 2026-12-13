# Preguntas frecuentes

## General

??? question "¿Qué es un SGBD?"
    El software que gestiona una base de datos: guarda los datos, controla quién accede, mantiene la integridad y resuelve las consultas SQL.

??? question "¿Por qué nativa en producción?"
    Más rendimiento, control total del bastionado y persistencia sin sorpresas. Docker se reserva para desarrollo y pruebas.

??? question "¿Qué es ACID?"
    Atomicidad (todo o nada), consistencia (de un estado válido a otro), aislamiento (las transacciones no se pisan) y durabilidad (lo confirmado no se pierde).

## Acceso y red

??? question "¿Por qué el puerto 3307?"
    Para esquivar escaneos automáticos del 3306. No es seguridad real por sí sola; se suma a las demás medidas.

??? question "¿Para qué `skip_name_resolve`?"
    No consulta DNS: conexiones más rápidas y nadie se hace pasar por otro equipo falseando el DNS.

??? question "¿Por qué ed25519?"
    La contraseña no viaja por la red y en el servidor solo se guarda una clave pública derivada. `mysql_native_password` usa SHA-1, débil.

??? question "¿Diferencia entre el error 1130 y el 1045?"
    1130: no existe cuenta para esa IP y se rechaza antes de pedir contraseña. 1045: contraseña incorrecta.

??? question "¿Cómo entra root?"
    Por unix_socket: solo siendo root de Linux con `sudo`. No hay contraseña que robar.

## TLS

??? question "¿Qué significa `verify-full`?"
    Cifra, comprueba la firma de la CA y comprueba que la IP está en el SAN del certificado.

??? question "¿Dónde está la clave de la CA?"
    Fuera de los servidores, en el PC Windows. El servidor no la necesita y quien la tenga puede fabricar certificados falsos.

## Seguridad y auditoría

??? question "¿Cómo se hace RLS si MariaDB no la tiene?"
    Con la vista `v_mis_informes`, que filtra por el usuario conectado.

??? question "¿Qué es `FORCE_PLUS_PERMANENT`?"
    Que nadie puede desactivar la auditoría en caliente, ni un intruso con privilegios.

??? question "¿Y la inyección SQL?"
    Se previene con consultas parametrizadas y mínimo privilegio; la auditoría la detecta porque registra cada consulta con su usuario y host.

## Copias

??? question "¿Por qué GPG?"
    Cifra con la llave pública: el script no necesita contraseña y en el servidor no hay nada que sirva para descifrar.

??? question "¿Por qué se restaura en otra base?"
    Para comprobar la copia sin riesgo: si estuviera mal, no se pierde la base buena.

??? question "¿Y si se pierden las frases de paso?"
    Las copias son irrecuperables por diseño. Por eso están en un gestor de contraseñas y hay certificado de revocación de GPG.
