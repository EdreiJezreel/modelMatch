# modelMatch

Base de datos en PostgreSQL con los precios de modelos de IA (2023-2026), normalizada a partir de dos archivos CSV de Kaggle.

## Requisitos

- Docker Desktop
- Git
- DBeaver

Los puertos 3000, 4005, 4566, 5432, 7474, 7687, 8080, 8501 y 8888 deben estar libres.

## 1. Clonar el repositorio

```bash
git clone https://github.com/EdreiJezreel/modelMatch.git
cd modelMatch
```

## 2. Configurar las variables de entorno

```bash
cp .env.example .env
```

Editar el archivo `.env`:

- Cambiar las contraseñas (sin espacios ni `#`). La de Neo4j debe tener 8 caracteres o más.
- En `PATH_JUPYTER`, escribir la ruta completa de la carpeta `lab`. Se obtiene con `echo "$(pwd)/lab"`.

## 3. Levantar los servicios

Con Docker Desktop abierto:

```bash
bash Launcher.sh
```

La primera vez tarda porque construye la imagen. La terminal debe quedar abierta. En otra terminal, `docker ps` debe mostrar 8 contenedores.

En Windows, ejecutar el comando desde Git Bash.

| Servicio | Dirección | Acceso |
| --- | --- | --- |
| Jupyter | http://localhost:8888 | `JUPYTER_TOKEN` |
| PostgreSQL | localhost:5432 | `POSTGRES_USER` y `POSTGRES_PASSWORD` |
| Grafana | http://localhost:3000 | `admin` / `admin` la primera vez |
| Databasus | http://localhost:4005 | Variables `DATABASUS_*` |
| Neo4j | http://localhost:7474 | `NEO4J_USER` y `NEO4J_PASSWORD` |
| Stackport | http://localhost:8080 | Sin contraseña |
| Página web | http://localhost:8501 | Sin contraseña |

## 4. Cargar los CSV

En Jupyter, abrir `notebooks/01_carga_csv_postgres.ipynb` y elegir **Run > Run All Cells**.

Las dos tablas deben mostrar `coincide: True`.

## 5. Crear la base normalizada

En DBeaver, crear una conexión PostgreSQL con host `localhost`, puerto `5432` y la base, usuario y contraseña del archivo `.env`. Dejar la conexión en modo **Auto-Commit**.

Ejecutar los archivos de `lab/sql/` en este orden:

| Orden | Archivo | Qué hace |
| --- | --- | --- |
| 1 | `01_tablespace.sql` | Crea el tablespace. Se ejecuta una sola vez |
| 2 | `02_esquema_normalizado.sql` | Crea las 8 tablas. Si se repite, borra sus datos |
| 3 | `03_carga_normalizada.sql` | Llena las tablas dentro de una transacción |
| 4 | `04_vistas.sql` | Crea las vistas |

El archivo `03_carga_normalizada.sql` **no se ejecuta completo**:

1. Seleccionar desde `BEGIN;` hasta el final de la verificación final y ejecutar.
2. Comprobar que las columnas `filas` y `esperado` sean iguales.
3. Si coinciden, ejecutar `COMMIT;`. Si no, ejecutar `ROLLBACK;`.
4. El bloque final es una demostración de `SAVEPOINT` y se ejecuta sentencia por sentencia. El `INSERT` con valor negativo debe fallar.

## 6. Verificar

En Jupyter, ejecutar `notebooks/02_verificacion_normalizacion.ipynb`. Debe mostrar `Todas las tablas coinciden: True`.

## 7. Seguridad, afinación y monitoreo

Ejecutar en DBeaver:

| Orden | Archivo | Qué hace |
| --- | --- | --- |
| 5 | `05_seguridad.sql` | Crea los roles y usuarios. Se ejecuta una sola vez |
| 6 | `06_consultas_ventana.sql` | Consultas con funciones de ventana |
| 7 | `07_afinacion.sql` | Mide las consultas, crea índices y vuelve a medir |

Las consultas de `lab/sql/monitoreo/` se usan para armar los paneles de Grafana.

El usuario `app_user` debe tener la contraseña de `APP_DB_PASSWORD`. Los pasos 8, 9 y 10 lo necesitan.

## 8. Lakehouse

En Jupyter, ejecutar en orden `notebooks/03_lakehouse_iceberg.ipynb` y `notebooks/04_consultas_lakehouse.ipynb`. Las tablas Iceberg se guardan en `lab/warehouse/`.

## 9. Neo4j y DynamoDB

En Jupyter, ejecutar `notebooks/05_grafo_neo4j.ipynb` y `notebooks/06_dynamodb.ipynb`. El grafo se revisa en Neo4j y la tabla en Stackport.

## 10. Página web

Abrir http://localhost:8501. Necesita los pasos anteriores:

| Sección | De dónde lee |
| --- | --- |
| Ranking | Vistas de PostgreSQL |
| Historial | Tablas Iceberg |
| Alternativas | Neo4j y PostgreSQL |
| Búsquedas | DynamoDB (la tabla se crea sola) |

## Detener el proyecto

```bash
docker compose down
```

Los datos se conservan. No usar `docker compose down -v` ni borrar la carpeta `tablespaces/`, porque la base se pierde o se daña.
