# Puntos 1 y 2 · Teoría

## Definiciones

**Bastionado (hardening):** reducir la superficie de ataque: quitar lo que sobra, cambiar lo inseguro por defecto, restringir el acceso y cifrar.

**Puesta en producción segura:** lo que se comprueba antes de dar servicio real: bastionado, copias probadas, monitorización, auditoría y documentación.

**Seguridad lógica:** proteger la información con software y procedimientos (control de acceso, autenticación, cifrado, auditoría y copias). En esta práctica son los puntos 8 a 13.

| Pilar | Cómo se aplica |
|---|---|
| Confidencialidad | TLS obligatorio, mínimo privilegio, vistas que ocultan datos |
| Integridad | Restricciones CHECK y FK, triggers, auditoría de cambios |
| Disponibilidad | Límites de conexiones, timeouts, healthcheck, copias |
| Trazabilidad | `server_audit`, `error.log`, tabla `auditoria_cambios` |

## ¿Qué es MariaDB?

Un **SGBD relacional** de código abierto. Es un **fork de MySQL** creado en 2009 por Monty Widenius cuando Oracle compró MySQL. Es compatible con MySQL (mismo protocolo y clientes) y tiene licencia GPLv2.

- Motor por defecto **InnoDB**: transaccional y **ACID** (atomicidad, consistencia, aislamiento, durabilidad).
- Replicación y Galera Cluster, plugins de autenticación (ed25519, unix_socket), TLS y auditoría (`server_audit`).
- Puesto 13 en DB-Engines (MySQL 2.º, PostgreSQL 4.º). Lo usan Wikipedia y las distribuciones Linux.

## ¿Nativa o Docker?

| | Nativa | Docker |
|---|---|---|
| Rendimiento | El máximo | Algo menor (capa extra) |
| Control del bastionado | Total | Depende de la imagen |
| Puesta en marcha | Más lenta | Segundos, reproducible |
| **Uso recomendado** | **Producción** | Desarrollo, pruebas, servicios auxiliares |
