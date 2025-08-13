# Swagger UI for Telegram Bot API — README

This README explains **how to run and configure** the provided `docker-compose.yml` service for Swagger UI using your `openapi.yml` (Telegram Bot API). It also documents each configurable option and common operations.

---

## Files

- `openapi.yml` — your OpenAPI 3 spec (already prepared).
- `swagger-initializer.js` — (optional, recommended) UI behavior config. If not provided, the container still works using `SWAGGER_JSON`.

> Directory layout (example):
```
/your-project/
├─ docker-compose.yml
├─ openapi.yml
└─ swagger-initializer.js   # optional
```

---

## Quick start

```bash
docker compose up -d
# open http://localhost:8080
```

In Swagger UI (top bar):
1) Choose a **Server** (e.g., `https://api.telegram.org/bot{token}`).  
2) Replace the `token` variable with your Bot Token.  
3) Open an operation (e.g., `/sendMessage`) → **Try it out** → **Execute**.

---

## docker-compose.yml (reference)

```yaml
services:
  swagger:
    image: swaggerapi/swagger-ui:latest
    container_name: swagger-ui
    ports:
      - "8080:8080"
    environment:
      SWAGGER_JSON: /etc/swagger/openapi.yml
      # BASE_URL: /docs  # if serving behind a subpath
    volumes:
      - ./openapi.yml:/etc/swagger/openapi.yml:ro
      - ./swagger-initializer.js:/usr/share/nginx/html/swagger-initializer.js:ro
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped
    read_only: true
    user: "1000:1000"
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: "256M"
```

---

## What you can configure

### 1) `ports`
- Maps container port `8080` to host `8080`.
- Change host port if occupied:
  ```yaml
  ports: ["18080:8080"]
  ```

### 2) `environment`
- `SWAGGER_JSON` — path **inside the container** to your spec. Must match the `volumes` mount path.  
- `BASE_URL` *(optional)* — if you serve UI under a subpath via reverse proxy (e.g., `/docs`). Some versions differ in behavior; when in doubt, let the proxy do subpath mapping instead.

> Tip: Prefer using `swagger-initializer.js` to control UI behavior (see below).

### 3) `volumes`
- `./openapi.yml:/etc/swagger/openapi.yml:ro` — mounts your spec into the container (read‑only).
- `./swagger-initializer.js:/usr/share/nginx/html/swagger-initializer.js:ro` — overrides UI boot script to fully customize Swagger UI (sorting, expansion, persist auth, multiple specs, etc.). Remove this line if you don’t need custom UI behavior.

### 4) `healthcheck`
- Keeps the service marked **healthy** only if `GET /` succeeds. Tweak timings as needed:
  ```yaml
  healthcheck:
    test: ["CMD", "wget", "-qO-", "http://localhost:8080/"]
    interval: 10s
    timeout: 3s
    retries: 5
  ```

### 5) `restart`
- `unless-stopped` is a sensible default for local use. Alternatives: `no`, `always`, `on-failure`.

### 6) Security / permissions
- `read_only: true` — serve files from a read‑only root filesystem.
- `user: "1000:1000"` — run as a non‑root user. If you see file permission issues on macOS/Windows, comment this line out or change UID/GID to your host user.

### 7) Resource limits (optional)
- The `deploy.resources.limits` block is most relevant in Swarm, but keeping it is fine for documentation:
  ```yaml
  deploy:
    resources:
      limits:
        cpus: "0.50"
        memory: "256M"
  ```

### 8) Networks (optional)
If you want to put Swagger UI behind an existing reverse proxy container:
```yaml
networks:
  web:
services:
  swagger:
    networks: [web]
    # proxy will route /docs -> swagger:8080
```

---

## `swagger-initializer.js` (recommended)

Use it to control UI behavior and (optional) **multiple servers**/**multiple specs**:

```js
// swagger-initializer.js
window.ui = SwaggerUIBundle({
  url: "/etc/swagger/openapi.yml",   // path inside the container
  dom_id: "#swagger-ui",
  deepLinking: true,
  docExpansion: "none",
  displayOperationId: true,
  defaultModelsExpandDepth: 0,
  defaultModelExpandDepth: 1,
  defaultModelRendering: "model",
  persistAuthorization: true,
  validatorUrl: null,
  operationsSorter: "alpha",
  tagsSorter: "alpha"
});
```

> If you ever want multiple specs:
> ```js
> window.ui = SwaggerUIBundle({
>   urls: [
>     { url: "/etc/swagger/openapi.yml", name: "Telegram Bot API" },
>     { url: "/etc/other.yml",           name: "Other Service" }
>   ],
>   urlsPrimaryName: "Telegram Bot API",
>   dom_id: "#swagger-ui",
>   deepLinking: true,
>   persistAuthorization: true
> });
> ```

---

## Pre‑set multiple **servers** in `openapi.yml`

You can offer a dropdown of servers at the top of Swagger UI by adding items in the spec:

```yaml
servers:
  - url: "https://api.telegram.org/bot{token}"
    variables:
      token:
        default: "123456:ABC-DEF1234..."
        description: "Official Telegram API"
  - url: "https://proxy.local.example.com/tg/bot{token}"
    variables:
      token:
        default: "123456:ABC-DEF1234..."
        description: "Your reverse proxy"
```

> After saving, restart the container: `docker compose restart swagger`.

---

## Operations

- **Start**: `docker compose up -d`
- **Stop**: `docker compose down`
- **Restart**: `docker compose restart swagger`
- **View logs**: `docker compose logs -f swagger`
- **Upgrade image**:
  ```bash
  docker compose pull swagger
  docker compose up -d
  ```

---

## Troubleshooting

- **404 / blank UI** — ensure `SWAGGER_JSON` **matches** the container path where you mounted `openapi.yml`.
- **Permission denied when reading openapi.yml** — remove or adjust `user: "1000:1000"`.
- **Port already in use** — change host port mapping (e.g., `18080:8080`).
- **CORS when trying requests** — the browser calls Telegram directly; if needed, route through your reverse proxy and add permissive CORS headers.

---

## Tips

- Keep `openapi.yml` in version control; Swagger UI image can be updated independently.
- If you want Swagger Editor locally for editing/testing: `docker run -p 8081:8080 swaggerapi/swagger-editor` and open `http://localhost:8081`.
