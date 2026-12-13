# Punto 9 · TLS obligatorio

Sin TLS, todo (contraseñas incluidas) viaja en texto plano. Con TLS va **en un sobre cerrado** y el cliente puede comprobar que habla con el servidor de verdad.

## Las piezas

```mermaid
flowchart TB
    CAK["ca-key.pem · sello de la CA<br/>guardado en Windows (P8_CA)"] -- "crea" --> CAC["ca-cert.pem<br/>certificado público de la CA"]
    CAK -- "firma" --> SC["server-cert.pem · DNI de leia<br/>SAN: 10.10.10.10 · 127.0.0.1 · leia · localhost"]
    SK["server-key.pem<br/>clave privada de leia · 640 root:mysql"] --> SRV
    SC --> SRV["MariaDB en leia<br/>require_secure_transport = ON<br/>tls_version = TLSv1.2,TLSv1.3"]
    CAC -- "copiado con scp" --> CLI["DBeaver en Windows<br/>serverSslCert = ca-cert.pem<br/>sslMode = verify-full"]
    CLI <== "TLS 1.3 · TLS_AES_256_GCM_SHA384" ==> SRV
```

| Fichero | Permisos | Por qué |
|---|---|---|
| `ca-key.pem` | Fuera de los servidores | Quien la tenga puede fabricar certificados falsos |
| `server-key.pem` | 640 root:mysql | Solo la lee MariaDB |
| `server-cert.pem`, `ca-cert.pem` | 644 | Son públicos |

- **CA**: la que firma, como la Policía que expide el DNI.
- **SAN**: en qué IPs y nombres vale el certificado (10.10.10.10, 127.0.0.1, leia, localhost).
- leia y devops tienen **cada una su propia CA**. Las claves de las CA están en el PC Windows, fuera de OneDrive.

## Configuración

```ini
# /etc/mysql/mariadb.conf.d/99-bastionado.cnf
ssl_ca   = /etc/mysql/ssl/ca-cert.pem
ssl_cert = /etc/mysql/ssl/server-cert.pem
ssl_key  = /etc/mysql/ssl/server-key.pem
require_secure_transport = ON
tls_version = TLSv1.2,TLSv1.3
```

- `require_secure_transport = ON`: rechaza toda conexión TCP sin cifrar (el socket local no se ve afectado).
- Solo TLS 1.2 y 1.3: las versiones 1.0 y 1.1 tienen vulnerabilidades conocidas.
- DBeaver: `sslMode = verify-full` → cifra, comprueba la firma de la CA **y** que la IP está en el SAN.

## Comprobación

```sql
SHOW SESSION STATUS LIKE 'Ssl_cipher';
-- antes:   (vacío)
-- después: TLS_AES_256_GCM_SHA384  (TLS 1.3)
```
