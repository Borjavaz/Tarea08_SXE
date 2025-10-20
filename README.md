# Tarea08_SXE

### Empezamos creando el archivo `docker-compose.yml`

Para su creacion consultamos la documentación de la imagen de **Wiki.js** y de **pgadmin**

- https://hub.docker.com/r/requarks/wiki
- https://hub.docker.com/r/dpage/pgadmin4/

---

### Para el archivo `docker-compose.yml` creo los siguientes contenedores:

**BD**

```yaml
  db:
    image: postgres:15-alpine
    container_name: postgres
    environment:
      POSTGRES_DB: sxe_pg_db
      POSTGRES_PASSWORD: sxe_user_password_db
      POSTGRES_USER: sxe_user_db
    logging:
      driver: none
    restart: unless-stopped
    volumes:
      - db-data:/var/lib/postgresql/data
```

---

**WIKI**

```yaml
  wiki:
    image: ghcr.io/requarks/wiki:2
    container_name: Wiki
    depends_on:
      - db
    environment:
      DB_TYPE: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: sxe_user_db
      DB_PASS: sxe_user_password_db
      DB_NAME: sxe_pg_db
    restart: unless-stopped
    ports:
      - "8080:3000"
```

---
**PGADMIN**

```yaml
  pgadmin:
      image: dpage/pgadmin4
      container_name: pgadmin
      depends_on:
        - db
      environment:
        PGADMIN_DEFAULT_EMAIL: borja@gmail.com
        PGADMIN_DEFAULT_PASSWORD: Borja1234
        PG_TYPE: postgres
        PG_HOST: db
        PG_PORT: 5432
        PG_USER: sxe_user_db
        PG_PASS: sxe_user_password_db
        PG_NAME: sxe_pg_db
      restart: unless-stopped
      ports:
        - "8081:80"
  volumes:
    db-data:
```
---

### Cuando ya tenemos esto, levantamos los contenedores con el comando:

```yaml
docker compose up
```
---

### Ahora si accedemos al puerto `8081`

<img width="957" height="706" alt="image" src="https://github.com/user-attachments/assets/742bdb67-90f3-4956-8b14-45ffa2a0ebd7" />

### Si accedemos al puerto `8080`

<img width="962" height="416" alt="image" src="https://github.com/user-attachments/assets/2e98f61e-1ceb-4d81-b220-4b54109d6b29" />

---

<img width="961" height="321" alt="image" src="https://github.com/user-attachments/assets/b1ea7453-0199-4c09-bd86-ebda495f387a" />

---

<img width="957" height="618" alt="image" src="https://github.com/user-attachments/assets/e1c9efd6-5097-4e94-a84b-f9bf2b3532fb" />


