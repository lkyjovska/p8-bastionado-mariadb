# Punto 12 · Triggers y Python

## Triggers

Un trigger es un **sensor** que salta solo cuando alguien toca una tabla.

- **BEFORE** (porteros): pueden **impedir** el cambio.
- **AFTER** (notarios): **apuntan** lo que pasó.

```mermaid
flowchart TB
    U(["aragorn hace INSERT / UPDATE / DELETE"]) --> B
    subgraph B["Triggers BEFORE · porteros"]
        direction LR
        B1["trg_herr_bi<br/>el nombre debe empezar por su letra"]
        B2["trg_herr_bu<br/>la letra (PK) no se cambia"]
        B3["trg_inf_bi<br/>propietario = quien conecta<br/>valida el email"]
    end
    B -- "si algo falla" --> X["SIGNAL SQLSTATE '45000'<br/>cambio RECHAZADO"]
    B -- "todo correcto" --> T[("Tabla modificada")]
    T --> A
    subgraph A["Triggers AFTER · notarios"]
        direction LR
        A1["trg_herr_au<br/>guarda antes y después en JSON"]
        A2["trg_herr_ad<br/>guarda la fila borrada"]
    end
    A --> L[("auditoria_cambios<br/>los usuarios no pueden borrarla")]
    classDef mal fill:#fde2e2,stroke:#c0392b
    class X mal
```

Los usuarios no pueden escribir ni borrar en `auditoria_cambios`: **no pueden borrar su rastro**.

## `p8_admin.py`

Script en Python con la librería **MySQLdb** (= psycopg) y el usuario `monitor` (mínimo privilegio):

| Orden | Qué hace |
|---|---|
| `salud` | Healthcheck del servidor |
| `rotar` | Cierra conexiones inactivas |
| `colgadas` | Detecta y corta transacciones abandonadas |
| `inventario` | Exporta el catálogo a CSV y JSON |

Usa **consultas parametrizadas**: no hay inyección SQL.
