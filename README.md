````markdown
# MySQL + phpMyAdmin con Docker

Este proyecto levanta un contenedor de **MySQL 8.4.6** junto con **phpMyAdmin 5.2.0** usando Docker Compose.

---

## Contenido del proyecto

- `docker-compose.yml` → define los servicios de MySQL y phpMyAdmin.
- `my-db-volume` → volumen para persistir los datos de MySQL.

---

## Servicios

1. **MySQL**
   - Contenedor: `mysql_container`
   - Puerto: `3307` en tu máquina → `3306` en el contenedor
   - Base de datos inicial: `mi_base_de_datos`
   - Usuarios:
     - Root: `root` / `root`
     - Usuario normal: `user` / `123456`

2. **phpMyAdmin**
   - Contenedor: `phpmyadmin_container`
   - Puerto: `8081` en tu máquina
   - Se conecta al servicio MySQL `db`.

---

## Instrucciones de uso

### 1. Levantar los contenedores
Desde la carpeta del proyecto, ejecutar en la terminal:
ingresar a mysqlv2

```bash
docker compose up -d
````

Esto levantará MySQL y phpMyAdmin en segundo plano.

---

### 2. Acceder a phpMyAdmin

Abrí tu navegador en:

```
http://localhost:8081
```

Login disponible:

* **Root**

  * Servidor: `db`
  * Usuario: `root`
  * Contraseña: `root`

* **Usuario normal**

  * Servidor: `db`
  * Usuario: `user`
  * Contraseña: `123456`

---

### 3. Detener y limpiar contenedores / volúmenes

Para bajar los contenedores y eliminar volúmenes asociados:

```bash
docker compose down [-v]
```

*** -v *** es opcional para eliminar los datos

Si querés limpiar completamente Docker (contenedores, volúmenes y redes no usados):

```bash
docker system prune -a --volumes -f
```

⚠️ Esto **elimina todo**, incluidas las bases de datos persistentes.

---

### 4. Volver a levantar

Después de limpiar, podés levantar todo de nuevo con:

```bash
docker compose up -d
```

---

### 5. Notas

* Siempre usar **`db`** como servidor dentro de phpMyAdmin; no usar `localhost`.
* Los datos se guardan en el volumen `my-db-volume`. Si lo eliminás con `docker compose down -v`, los datos se pierden.

---

Con esto ya podés levantar tu entorno MySQL + phpMyAdmin rápidamente y tener usuarios configurados para pruebas.

```

---

Si querés, puedo también **hacer una versión resumida con pasos rápidos**, tipo “cheat sheet” para usarlo en clase o pruebas rápidas. ¿Querés que haga eso?
```
