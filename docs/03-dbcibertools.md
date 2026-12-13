# Punto 3 · dbCibertools

Una base recién bastionada está vacía: **dbCibertools** es el material con el que se prueban roles, vistas, auditoría, índices y copias.

- La clave primaria es **una letra del abecedario**; cada letra es una herramienta de ciberseguridad (A = Aircrack-ng, N = Nmap…).
- 26 herramientas en 9 categorías.
- Juego de caracteres `utf8mb4` (tildes y ñ correctas).

## Estructura

```mermaid
erDiagram
    CATEGORIAS ||--o{ HERRAMIENTAS : agrupa
    CATEGORIAS {
        int id PK
        varchar nombre
    }
    HERRAMIENTAS {
        char letra PK "CHECK: solo A-Z"
        varchar nombre
        varchar funcion
        int categoria_id FK
        enum licencia
    }
```

## Tipos de sentencias del script

| Tipo | Para qué | Ejemplos |
|---|---|---|
| **DDL** | Definir la estructura | `CREATE DATABASE`, `CREATE TABLE` |
| **DML** | Manejar los datos | `INSERT`, `UPDATE`, `SELECT` |
| **DCL** | Dar o quitar permisos | `GRANT`, `REVOKE` |

!!! success "Prueba negativa"
    Insertar la "letra" `1` falla con `CONSTRAINT chk_letra failed`: la base se protege sola.

El script funciona sin errores en las dos máquinas: el `GRANT` a sam solo se aplica si sam existe.
