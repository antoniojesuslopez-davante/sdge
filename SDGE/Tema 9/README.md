# Laboratorio ERP: Odoo 20 y Dolibarr con Docker

**2.º DAM · Sistemas de Gestión Empresarial · Windows 11**

Objetivo: desplegar dos ERP independientes, administrar sus bases de datos y comprender la arquitectura de contenedores. Duración orientativa: 2–3 horas, según descargas y preparación previa.

## Índice

1. [Fundamentos](#1-fundamentos)
2. [Preparación de Windows](#2-preparación-de-windows)
3. [Primer contenedor](#3-primer-contenedor)
4. [Odoo y pgAdmin](#4-odoo-y-pgadmin)
5. [Dolibarr y phpMyAdmin](#5-dolibarr-y-phpmyadmin)
6. [Administración](#6-administración)
7. [Prácticas](#7-prácticas)
8. [Problemas frecuentes](#8-problemas-frecuentes)
9. [Documentación](#9-documentación)

## 1. Fundamentos

Docker permite empaquetar aplicaciones y dependencias en imágenes reproducibles y ejecutarlas como contenedores aislados. Una imagen es una plantilla; un contenedor es una instancia de esa plantilla, con una capa de escritura propia. A diferencia de una máquina virtual tradicional, los contenedores Linux comparten el núcleo Linux del entorno que los ejecuta. En Windows, Docker Desktop utiliza WSL 2 para proporcionar ese entorno Linux.

| Concepto | Significado |
|---|---|
| Docker Engine | Motor que crea y ejecuta contenedores |
| Docker Desktop | Aplicación que integra motor, interfaz y herramientas en Windows |
| WSL 2 | Entorno Linux virtualizado integrado en Windows |
| Docker Hub | Registro de imágenes |
| Imagen y etiqueta | Plantilla y referencia de versión, por ejemplo `postgres:17` |
| Contenedor | Instancia de una imagen |
| Volumen | Datos persistentes gestionados por Docker |
| Bind mount | Archivo o carpeta del anfitrión montado en un contenedor |
| Red | Comunicación entre servicios; incluye resolución DNS por nombre |
| Puerto | Punto de acceso a un servicio |
| Docker Compose | Describe varios servicios mediante YAML |
| `.env` | Variables que Compose utiliza para sustituir valores en YAML |

```mermaid
flowchart TD
 W[Windows 11] --> D[Docker Desktop / WSL 2]
 D --> O[Red odoo20_default]
 D --> L[Red dolibarr_default]
 O --> A[Odoo :8069]
 O --> P[pgAdmin :5050]
 A --> B[(PostgreSQL 17)]
 P --> B
 L --> C[Dolibarr :8090]
 L --> M[phpMyAdmin :8091]
 C --> E[(MariaDB 11.4)]
 M --> E
```

Los puertos publicados se vinculan a `127.0.0.1`: solo se accede desde el propio equipo. Las bases de datos no publican puertos en Windows. GLPI, si existe, permanece intacto en su propio proyecto.

## 2. Preparación de Windows

Requisitos: Windows 11 compatible, virtualización habilitada, 8 GB RAM como mínimo (16 recomendados), 20–40 GB libres, conexión a Internet y VS Code o Bloc de notas.

### 2.1. Comprobaciones como alumno (PowerShell normal)

```powershell
whoami
$env:USERPROFILE
wsl --status
wsl --version
wsl -l -v
```

Docker requiere WSL 2.1.5 o superior según su documentación. Si WSL ya está habilitado, prueba:

```powershell
wsl --update
wsl --set-default-version 2
```

Si hay un error de permisos, informa al profesor. No intentes eludir las políticas del centro.

### 2.2. Solo para el administrador del centro, si WSL no está habilitado

En PowerShell elevado:

```powershell
wsl --install --no-distribution
```

Reiniciar Windows si se solicita y comprobar `wsl --version`. Si es necesario, ejecutar `wsl --update` con los permisos requeridos. No es obligatorio instalar Ubuntu para usar Docker Desktop. La activación inicial de WSL requiere administración; una cuenta estándar no puede garantizar este paso. Comprobar también la virtualización en Administrador de tareas > Rendimiento > CPU.

### 2.3. Docker Desktop por usuario

Descargar el instalador desde https://docs.docker.com/desktop/setup/install/windows-install/ . Seleccionar instalación **Per-user** y backend **WSL 2**. En versiones actuales esta modalidad permite instalar y actualizar sin administrador si WSL ya está preparado y las políticas del centro lo permiten.

Alternativa por terminal, si el instalador está en Descargas (ajustar la ruta si es distinta):

```powershell
Start-Process -FilePath "$env:USERPROFILE\Downloads\Docker Desktop Installer.exe" -Wait -ArgumentList 'install','--user','--backend=wsl-2'
```

Si la versión del instalador no admite `--user`, solicitar al administrador la instalación compatible. No añadir alumnos indiscriminadamente al grupo `docker-users`. Abrir Docker Desktop desde Inicio, aceptar las condiciones si el centro lo autoriza y esperar a que el motor arranque. Abrir una nueva terminal PowerShell.

```powershell
docker version
docker compose version
docker info --format '{{.OSType}}'
```

El último comando debe mostrar `linux`. No continuar si no funciona el motor.

## 3. Primer contenedor

```powershell
docker run --rm hello-world
docker image ls
docker ps -a
docker volume ls
docker network ls
```

`run` descarga la imagen si falta y ejecuta un contenedor; `--rm` elimina el contenedor al terminar, no la imagen.

Comprobar puertos antes de instalar:

```powershell
docker ps --format 'table {{.Names}}\t{{.Ports}}'
Get-NetTCPConnection -State Listen -LocalPort 8069,5050,8090,8091 -ErrorAction SilentlyContinue
```

Si alguno está ocupado, consultar al profesor. No detener GLPI ni otros servicios ajenos.

Crear las carpetas personales:

```powershell
$base = Join-Path $env:USERPROFILE 'Docker'
New-Item -ItemType Directory -Force -Path "$base\odoo20", "$base\dolibarr" | Out-Null
Set-Location $base
Get-Location
```

Los archivos de configuración quedan en el perfil; los volúmenes se almacenan en el disco virtual de Docker, no necesariamente en esta carpeta.

## 4. Odoo y pgAdmin

### 4.1. Preparar archivos

```powershell
Set-Location "$env:USERPROFILE\Docker\odoo20"
New-Item -ItemType Directory -Force -Path addons,config | Out-Null
```

Los siguientes bloques PowerShell crean archivos directamente. Las comillas simples de los here-strings impiden que PowerShell sustituya las variables `${...}` de Compose. No copiar los delimitadores Markdown. Si ya existen archivos, estos comandos los sobrescriben: usar una carpeta nueva o conservar copia previa.

```powershell
@'
POSTGRES_USER=odoo
POSTGRES_PASSWORD=OdooDB2026
POSTGRES_DB=postgres
PGADMIN_DEFAULT_EMAIL=admin@example.com
PGADMIN_DEFAULT_PASSWORD=PgAdmin2026
'@ | Set-Content -Encoding ascii .env
@'
[options]
admin_passwd = OdooMaster2026
addons_path = /mnt/extra-addons
data_dir = /var/lib/odoo
list_db = True
http_enable = True
http_interface = 0.0.0.0
http_port = 8069
'@ | Set-Content -Encoding ascii config/odoo.conf
@'
.env
config/odoo.conf
backups/
'@ | Set-Content -Encoding ascii .gitignore
```

Credenciales exclusivamente de laboratorio. No reutilizarlas en producción ni subir archivos reales con secretos a GitHub.

```powershell
@'
name: odoo20
services:
  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U odoo -d postgres"]
      interval: 10s
      timeout: 5s
      retries: 12
  web:
    image: odoo:20.0
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:8069:8069"
    environment:
      HOST: db
      USER: ${POSTGRES_USER}
      PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - odoo_data:/var/lib/odoo
      - ./addons:/mnt/extra-addons
      - ./config/odoo.conf:/etc/odoo/odoo.conf:ro
  pgadmin:
    image: dpage/pgadmin4:latest
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports:
      - "127.0.0.1:5050:80"
    volumes:
      - pgadmin_data:/var/lib/pgadmin
volumes:
  postgres_data:
  odoo_data:
  pgadmin_data:
'@ | Set-Content -Encoding ascii compose.yaml
```

`depends_on` espera al estado saludable de PostgreSQL. `restart` controla el reinicio automático. `ro` monta la configuración en solo lectura. Compose crea una red propia y tres volúmenes. `db` es el nombre DNS interno del servicio, no una IP fija.

**Importante:** Odoo 20 debe escuchar en `0.0.0.0` dentro del contenedor para recibir las peticiones redirigidas por Docker. La publicación `127.0.0.1:8069:8069` limita el acceso desde Windows al propio equipo. Son dos interfaces distintas.

### 4.2. Descargar y arrancar

```powershell
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=80 web
```

Si un comando falla, resolver el error antes de continuar. Abrir http://localhost:8069 (puede tardar varios minutos).

Antes de crear la base de datos, comprobar que el registro de arranque muestra `HTTP service running on 0.0.0.0:8069` y que existe respuesta HTTP:

```powershell
curl.exe -I http://127.0.0.1:8069/web/database/manager
```

Si no carga, consultar el apartado 8. Un puerto TCP accesible no garantiza que el servidor HTTP responda.

Crear la base de datos con estos valores:

| Campo | Valor |
|---|---|
| Master password | OdooMaster2026 |
| Database name | empresa_odoo |
| Email | admin@example.com |
| Password | OdooAdmin2026 |
| Language | Español |
| Country | España |
| Demo data | Activado |

La contraseña maestra administra bases de datos; no es la contraseña de acceso al ERP ni la de PostgreSQL. Instalar Empleados y Contactos desde Aplicaciones; opcionalmente Ventas, CRM y Ausencias según disponibilidad Community.

### 4.3. pgAdmin

Abrir http://localhost:5050 e iniciar sesión con `admin@example.com` / `PgAdmin2026`. En Servers > Register > Server:

| Pestaña/campo | Valor |
|---|---|
| General / Name | PostgreSQL Odoo |
| Connection / Host | db |
| Port | 5432 |
| Maintenance database | postgres |
| Username | odoo |
| Password | OdooDB2026 |

Guardar. Desplegar Databases > empresa_odoo > Schemas > public > Tables. Abrir Query Tool sobre empresa_odoo.

```sql
SELECT version();
SELECT table_name FROM information_schema.tables WHERE table_schema='public' ORDER BY table_name;
SELECT id, name, email FROM res_partner ORDER BY id LIMIT 20;
SELECT id, name, work_email FROM hr_employee;
```

La última consulta requiere el módulo Empleados. No modificar tablas directamente: se omitirían las reglas de negocio del ERP.

## 5. Dolibarr y phpMyAdmin

### 5.1. Crear archivos

```powershell
Set-Location "$env:USERPROFILE\Docker\dolibarr"
@'
MARIADB_ROOT_PASSWORD=MariaRoot2026
MARIADB_DATABASE=dolibarr
MARIADB_USER=doliuser
MARIADB_PASSWORD=DoliDB2026
DOLI_ADMIN_LOGIN=admin
DOLI_ADMIN_PASSWORD=Dolibarr2026
'@ | Set-Content -Encoding ascii .env
@'
.env
backups/
'@ | Set-Content -Encoding ascii .gitignore
@'
name: dolibarr
services:
  mariadb:
    image: mariadb:11.4
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${MARIADB_ROOT_PASSWORD}
      MARIADB_DATABASE: ${MARIADB_DATABASE}
      MARIADB_USER: ${MARIADB_USER}
      MARIADB_PASSWORD: ${MARIADB_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 10s
      timeout: 5s
      retries: 12
  web:
    image: dolibarr/dolibarr:latest
    restart: unless-stopped
    depends_on:
      mariadb:
        condition: service_healthy
    ports:
      - "127.0.0.1:8090:80"
    environment:
      DOLI_INSTALL_AUTO: "1"
      DOLI_INIT_DEMO: "0"
      DOLI_DB_TYPE: mysqli
      DOLI_DB_HOST: mariadb
      DOLI_DB_HOST_PORT: "3306"
      DOLI_DB_NAME: ${MARIADB_DATABASE}
      DOLI_DB_USER: ${MARIADB_USER}
      DOLI_DB_PASSWORD: ${MARIADB_PASSWORD}
      DOLI_URL_ROOT: http://localhost:8090
      DOLI_ADMIN_LOGIN: ${DOLI_ADMIN_LOGIN}
      DOLI_ADMIN_PASSWORD: ${DOLI_ADMIN_PASSWORD}
    volumes:
      - dolibarr_documents:/var/www/documents
      - dolibarr_custom:/var/www/html/custom
  phpmyadmin:
    image: phpmyadmin:latest
    restart: unless-stopped
    depends_on:
      mariadb:
        condition: service_healthy
    environment:
      PMA_HOST: mariadb
      PMA_PORT: "3306"
    ports:
      - "127.0.0.1:8091:80"
volumes:
  mariadb_data:
  dolibarr_documents:
  dolibarr_custom:
'@ | Set-Content -Encoding ascii compose.yaml
```

### 5.2. Arrancar

```powershell
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100 web
```

Abrir http://localhost:8090 e iniciar sesión con `admin` / `Dolibarr2026`. La instalación automática puede tardar. Configurar Empresa/Organización: Empresa DAM SL, España, EUR. Activar Terceros, Productos, Usuarios y grupos, Proyectos y Permisos/Vacaciones si están disponibles.

### 5.3. phpMyAdmin

Abrir http://localhost:8091 con `doliuser` / `DoliDB2026`. Seleccionar `dolibarr` y abrir SQL:

```sql
SELECT VERSION();
SHOW TABLES;
SELECT rowid, login, firstname, lastname FROM llx_user;
SELECT rowid, nom, email FROM llx_societe;
```

El prefijo habitual es `llx_`. Las tablas dependen de la versión y configuración.

## 6. Administración

| Servicio | URL | Usuario | Contraseña de laboratorio |
|---|---|---|---|
| Odoo | http://localhost:8069 | admin@example.com | OdooAdmin2026 |
| pgAdmin | http://localhost:5050 | admin@example.com | PgAdmin2026 |
| Dolibarr | http://localhost:8090 | admin | Dolibarr2026 |
| phpMyAdmin | http://localhost:8091 | doliuser | DoliDB2026 |

```powershell
docker compose ls
docker ps
docker stats --no-stream
docker volume ls
docker network ls
```

Entrar en la carpeta del proyecto antes de utilizar Compose:

```powershell
cd "$env:USERPROFILE\Docker\odoo20"
docker compose stop
docker compose start
docker compose restart
docker compose logs --tail=50
docker compose exec db psql -U odoo -d empresa_odoo
```

En psql, `\dt` lista tablas y `\q` sale.

```powershell
cd "$env:USERPROFILE\Docker\dolibarr"
docker compose exec mariadb mariadb -u doliuser -p dolibarr
```

Introducir DoliDB2026; `SHOW TABLES;` lista tablas y `exit;` sale.

`docker compose down` elimina contenedores y red del proyecto, conservando los volúmenes. `docker compose up -d` los recrea. **No ejecutar `docker compose down -v` salvo que el profesor autorice perder todos los datos del proyecto.** No usar limpiezas globales ni restablecer Docker Desktop si existe GLPI.

Copias: Odoo permite descargar un ZIP desde http://localhost:8069/web/database/manager con la contraseña maestra. En Dolibarr exportar SQL desde phpMyAdmin y conservar también documentos y módulos personalizados. Una exportación SQL por sí sola no es una copia completa del ERP.

## 7. Prácticas

1. Identifica los seis contenedores, sus imágenes y las dos redes. Explica por qué hay dos servidores de bases de datos.
2. Crea un contacto ficticio con un identificador propio en Odoo y un tercero equivalente en Dolibarr. Localízalos con SQL y captura los resultados.
3. Crea tres empleados en Odoo y tres usuarios en Dolibarr. Compara los modelos de datos (usuario no equivale necesariamente a empleado).
4. Detén y vuelve a arrancar cada proyecto. Comprueba que los datos siguen existiendo. Explica el papel de los volúmenes.
5. Compara consumo de RAM con `docker stats --no-stream`. Explica la diferencia entre el puerto publicado y el puerto interno.
6. Entrega capturas de ambos ERP, consultas SQL y una explicación breve de imagen, contenedor, volumen y red. No incluyas contraseñas reales ni archivos `.env`.

## 8. Problemas frecuentes

### Odoo arranca pero la página no carga

Si pgAdmin funciona y los registros de Odoo indican `HTTP service running on 127.0.0.1:8069`, revisar la interfaz HTTP del contenedor. Desde PowerShell:

```powershell
Set-Location "$env:USERPROFILE\Docker\odoo20"
docker compose ps -a
docker compose logs --tail=80 web
code .\config\odoo.conf
```

Añadir o corregir estas opciones dentro de `[options]`, sin duplicarlas y conservando las demás opciones y contraseñas:

```ini
http_enable = True
http_interface = 0.0.0.0
http_port = 8069
```

Guardar y ejecutar:

```powershell
docker compose restart web
docker compose logs --tail=30 web
curl.exe -I http://127.0.0.1:8069/web/database/manager
```

Si el cambio no se refleja, recrear solo el servicio web:

```powershell
docker compose up -d --force-recreate --no-deps web
```

No borrar volúmenes ni modificar GLPI. Mantener el puerto publicado en `127.0.0.1:8069:8069`.

### Advertencia sobre extra-addons

Si aparece `invalid addons directory '/mnt/extra-addons', skipped`, comprobar la carpeta y el montaje:

```powershell
Test-Path .\addons
New-Item -ItemType Directory -Force -Path addons | Out-Null
docker compose exec web ls -ld /mnt/extra-addons
```

Comprobar que `compose.yaml` contiene `./addons:/mnt/extra-addons` en los volúmenes de `web`. Si no se necesitan módulos personalizados, se puede retirar la opción `addons_path` de `odoo.conf` y reiniciar el servicio web. Esta advertencia no explica por sí sola el fallo HTTP.

### Otros problemas

- **Acceso denegado / UAC:** solicitar ayuda al administrador. No desactivar protecciones.
- **Docker daemon no disponible:** abrir Docker Desktop, esperar y comprobar `docker version`.
- **Puerto ocupado:** comprobar `docker ps` y `Get-NetTCPConnection`; cambiar solo el puerto izquierdo de la publicación en el proyecto propio. En Dolibarr ajustar también `DOLI_URL_ROOT`.
- **pgAdmin no conecta:** usar `db`, no localhost; comprobar `docker compose ps` y `docker compose logs db` desde Odoo.
- **Contraseña incorrecta:** cambiar `.env` no modifica credenciales de una base de datos ya inicializada. Consultar al profesor antes de borrar volúmenes.
- **Manifest unknown:** comprobar `docker manifest inspect odoo:20.0`; no cambiar de versión sin acordarlo.
- **Descargas lentas o límites del registro:** escalonar las descargas, consultar al profesor; no desactivar el proxy ni las políticas del centro.
- **YAML incorrecto:** ejecutar `docker compose config --quiet`; revisar sangría y no usar tabuladores.
- **Poca memoria:** detener un proyecto con `docker compose stop` antes de trabajar con el otro.

## 9. Documentación

- [Docker Desktop Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Permisos en Windows](https://docs.docker.com/desktop/setup/install/windows-permission-requirements/)
- [Microsoft WSL](https://learn.microsoft.com/windows/wsl/install)
- [Docker Compose](https://docs.docker.com/compose/)
- [Imagen oficial Odoo](https://hub.docker.com/_/odoo)
- [Dolibarr Docker](https://github.com/Dolibarr/dolibarr-docker)
- [pgAdmin](https://www.pgadmin.org/docs/)
- [phpMyAdmin](https://docs.phpmyadmin.net/)

**Nota de reproducibilidad:** Odoo 20.0 figura en el registro oficial. Las etiquetas `latest` de Dolibarr, pgAdmin y phpMyAdmin pueden cambiar; el profesor debe probarlas antes de clase y fijar etiquetas o digests para que todos utilicen la misma versión. Los comandos se han preparado a partir de documentación oficial, pero no se han ejecutado en los equipos del aula.
