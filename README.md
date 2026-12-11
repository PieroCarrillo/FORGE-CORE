# FORGE CORE · Tienda de componentes de PC

**React y TypeScript · Node.js y Express · MariaDB · MongoDB Atlas · Docker · AWS EC2**

Desarrollé una tienda web para el curso de Sistemas Operativos. El cliente puede buscar componentes, armar un carrito, simular el pago y consultar sus pedidos. Desde el panel de administración se gestionan productos, inventario y reseñas, y se revisa el consumo de recursos del servidor.

[Interfaz](frontend/) · [API REST](backend/src/server.ts) · [Control de inventario](database/procedures.sql) · [Despliegue](docker-compose.aws.yml)

## ¿Qué ocurre si dos personas intentan comprar la última unidad?

El carrito limita las cantidades según el stock disponible. Como el inventario puede cambiar entre la selección y el pago, el servidor vuelve a comprobarlo durante la compra.

1. La API recibe el pedido en `POST /api/orders/simulated-payment` y llama a [`sp_create_simulated_order`](database/procedures.sql).
2. MariaDB inicia una transacción y bloquea la fila del producto con `SELECT ... FOR UPDATE` antes de comprobar las unidades.
3. Si todos los artículos están disponibles, el procedimiento registra el pedido y descuenta las cantidades. Si falta stock o se produce un error, `ROLLBACK` revierte la operación completa.

## Arquitectura

```mermaid
flowchart LR
    U["Navegador"] --> N["Nginx"]
    subgraph App["EC2 · Aplicación"]
        N --> F["React + TypeScript"]
        N -->|API| B["Node.js + Express"]
        W["Métricas de Linux"]
    end
    B -->|Pedidos e inventario| M[("MariaDB en EC2")]
    W --> M
    B -->|Reseñas y votos| A[("MongoDB Atlas")]
```

| Capa | Implementación |
| --- | --- |
| Interfaz | Siete vistas con React, TypeScript, Tailwind CSS y Vite. El panel comparte la paginación entre cinco listas. |
| API | Express gestiona autenticación, permisos, catálogo, pedidos y administración. |
| Datos | MariaDB conserva usuarios, productos, inventario y pedidos. MongoDB Atlas almacena reseñas, votos y moderación en `product_reviews`. |
| Métricas | Un proceso de Node.js recoge datos de CPU, memoria, disco y procesos de Linux. |
| Infraestructura | Docker Compose ejecuta la web y la API. Nginx sirve la aplicación y dirige las peticiones a Express. La API se comunica con MariaDB por la red privada de AWS. |

## Ejecución local

Se necesitan Node.js, npm y MariaDB. Ejecuta los comandos desde la raíz del repositorio. Usa terminales separadas para la API y la interfaz.

### 1. Preparar la base de datos

> [!WARNING]
> [`database/schema.sql`](database/schema.sql) elimina tablas existentes para reconstruir el esquema `forge_core`. Utiliza una instancia de desarrollo sin datos que necesites conservar.

```bash
mysql -u root -p < database/schema.sql
mysql -u root -p forge_core < database/procedures.sql
mysql -u root -p forge_core < database/seed.sql
mysql -u root -p forge_core < database/migrations/002_insert_50_catalog_products.sql
mysql -u root -p forge_core < database/migrations/004_add_auth_roles_and_profile.sql
```

### 2. Iniciar la API

Copia `backend/.env.example` en `backend/.env` y configura la conexión local. Para habilitar las reseñas, define `MONGODB_URI` y `MONGODB_DB`. El catálogo y el flujo de compra admiten el uso sin MongoDB.

```bash
cd backend
npm install
npm run dev
```

Comprueba la conexión de la API con MariaDB desde otra terminal.

```bash
curl http://localhost:4000/api/health
```

### 3. Abrir la tienda

```bash
cd frontend
npm install
npm run dev
```

Abre [localhost:5173](http://localhost:5173) o la dirección que indique Vite.

<details>
<summary>Cuentas de demostración para el entorno local</summary>

Estas credenciales son solo para la demo academica. No corresponden a cuentas reales ni a secretos de AWS.

```text
Admin:
usuario: master
password: MasterForge2026!

Cliente:
usuario: cliente
password: ClienteForge2026!
```

</details>

### 4. Probar el recorrido de compra

- Entra como cliente, filtra el catálogo e intenta añadir más unidades de las disponibles.
- Confirma un pago simulado y revisa el pedido desde tu perfil.
- Entra como administrador y comprueba la variación de inventario en el panel.

## Despliegue en AWS

La aplicación y la base de datos se ejecutan en dos instancias de Ubuntu Server. El grupo de seguridad de MariaDB admite conexiones al puerto `3306` desde el servidor de la aplicación. La API se conecta con el usuario `forge_app`.

<details>
<summary>Contenedores, configuración y comandos de diagnóstico</summary>

El [archivo de Docker Compose](docker-compose.aws.yml) define los contenedores `forge-core-web` y `forge-core-api`. Nginx recibe las peticiones públicas. La configuración del backend se lee de `/opt/forge-core/backend/.env`. Para usar Atlas, configura `MONGODB_URI` y permite el acceso desde la IP de la aplicación.

Consulta el estado y los registros en la instancia de la aplicación.

```bash
cd /opt/forge-core
sudo docker compose -f docker-compose.aws.yml ps
sudo docker compose -f docker-compose.aws.yml logs -f api
sudo docker compose -f docker-compose.aws.yml logs -f web
sudo systemctl status nginx --no-pager
curl http://127.0.0.1/api/health
```

Comprueba el servicio en la instancia de MariaDB.

```bash
sudo systemctl status mariadb --no-pager
sudo mysql forge_core
```

</details>

## Referencia técnica

[Manual de usuario](docs/manual-usuario.md) · [Despliegue con Docker](docs/docker-aws.md) · [Reseñas con MongoDB Atlas](docs/mongodb-atlas-comunidad.md)

- [Esquema](database/schema.sql), [procedimientos almacenados](database/procedures.sql) y [datos iniciales](database/seed.sql).
- [Migración de autenticación, roles y perfiles](database/migrations/004_add_auth_roles_and_profile.sql).
- Contenedores del [frontend](frontend/Dockerfile) y el [backend](backend/Dockerfile).
- [API y validaciones](backend/src/server.ts). Las operaciones administrativas requieren una sesión con los permisos correspondientes.
- `deploy/` contiene archivos de despliegue para AWS, Nginx y systemd. `docs/` reúne el informe, el manual y las evidencias del proyecto. `scripts/` incluye utilidades locales.

<details>
<summary>Endpoints principales</summary>

| Método | Endpoint | Descripción |
| --- | --- | --- |
| GET | `/api/health` | Verifica backend y conexión con MariaDB. |
| POST | `/api/auth/login` | Inicia sesión y devuelve un token. |
| POST | `/api/auth/register` | Crea cliente nuevo. |
| GET | `/api/auth/me` | Devuelve usuario autenticado. |
| GET | `/api/products` | Lista productos activos. |
| GET | `/api/products/:slug` | Devuelve detalle de producto. |
| POST | `/api/orders/simulated-payment` | Crea pedido simulado y descuenta stock. |
| GET | `/api/account/orders` | Lista pedidos del usuario autenticado. |
| GET | `/api/products/:id/reviews` | Lista reseñas publicadas del producto. |
| POST | `/api/products/:id/reviews` | Crea reseña autenticada en MongoDB. |
| GET | `/api/account/reviews` | Lista reseñas del usuario autenticado. |
| POST | `/api/reviews/:id/helpful` | Marca una reseña como útil. |
| GET | `/api/admin/dashboard` | Muestra los indicadores del panel de administración. |
| GET | `/api/admin/users` | Lista usuarios, solo para administración. |
| GET | `/api/admin/reviews` | Lista reseñas para moderación, solo para administración. |
| DELETE | `/api/admin/reviews/:id` | Oculta una reseña, solo para administración. |
| GET | `/api/admin/system-metrics` | Lista métricas del servidor, solo para administración. |
| POST | `/api/admin/products` | Crea producto, solo para administración. |

</details>

Las credenciales reales se configuran fuera del repositorio. Los pagos son simulados y las cuentas de prueba se destinan al entorno de demostración.
