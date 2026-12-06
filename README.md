# Infra – Entorno Docker del Sistema de Gestión Logística e Inventario

Orquestación con Docker Compose del proyecto del **Grupo 6 – Ingeniería de Software 2026-II (UNA Puno)**.

| Servicio | Imagen | Puerto local |
|---|---|---|
| `backend` | PHP 8.4-FPM (Laravel 13) | – |
| `nginx` | nginx:stable-alpine | http://localhost:8000 |
| `db` | mysql:8.4 | localhost:3307 |
| `frontend` | node:26-alpine (Vite) | http://localhost:5173 |

## 1. Clonar los repos uno al lado del otro
```powershell
mkdir Proyecto_ingenieria-software; cd Proyecto_ingenieria-software
git clone https://github.com/wdominic6/inventario-electronico-infra.git infra
git clone https://github.com/wdominic6/inventario-electronico-backend.git backend
git clone https://github.com/wdominic6/inventario-electronico-frontend.git frontend
git clone https://github.com/wdominic6/inventario-electronico-docs.git docs
```
Resultado:
```
Proyecto_ingenieria-software/
├── infra/      ← ejecuta docker compose desde aquí
├── backend/
├── frontend/
└── docs/
```

## 2. Primera vez
```powershell
cd infra
Copy-Item .env.example .env
Copy-Item ..\backend\.env.example ..\backend\.env
docker compose up -d --build
docker compose exec backend composer install
docker compose exec backend php artisan key:generate
docker compose exec backend php artisan migrate
```

## 3. Uso diario
```powershell
docker compose up -d        # levantar
docker compose logs -f      # ver logs
docker compose down         # detener (los datos de MySQL se conservan en el volumen db_data)
docker compose down -v      # detener y BORRAR la base de datos
```

## Comprobación rápida
- http://localhost:8000/up debe responder **200**.
- http://localhost:5173 muestra la app Vue.
- http://localhost:5173/api/auth/me debe responder **401** en JSON (el proxy hacia la API funciona).

## 4. Despliegue en entorno web de pruebas / producción (`infra#2`)
El archivo `compose.prod.yaml` empaqueta la aplicación en modo pruebas/producción (`APP_ENV=production`, `APP_DEBUG=false`) detrás de un único servidor Nginx que entrega el bundle compilado de Vue (`frontend/dist`) y redirige `/api/*` y `/up` hacia PHP-FPM (`backend:9000`), manteniendo MySQL 8.4 aislado en la red interna sin exponer puertos al host.

### Pasos de despliegue
```powershell
cd infra
Copy-Item .env.prod.example .env.prod
# 1) Editar .env.prod con contraseñas seguras y pegar el APP_KEY generado:
docker compose exec backend php artisan key:generate --show

# 2) Compilar frontend y levantar el stack de pruebas/producción:
docker compose -f compose.prod.yaml --env-file .env.prod up -d --build

# 3) Ejecutar migraciones y datos iniciales (solo la primera vez):
docker compose -f compose.prod.yaml --env-file .env.prod exec backend php artisan migrate --force --seed
```
En un servidor dedicado (sin compartir el código fuente con el entorno de desarrollo), opcionalmente se pueden generar las cachés de Laravel:
```bash
docker compose -f compose.prod.yaml --env-file .env.prod exec backend php artisan config:cache
docker compose -f compose.prod.yaml --env-file .env.prod exec backend php artisan route:cache
```

### Comprobaciones del despliegue (`http://localhost:8080`)
| Ruta | Comportamiento esperado |
| :--- | :--- |
| `http://localhost:8080/` | Sirve la SPA compilada (`200 OK`, cabeceras `X-Frame-Options: DENY` y `X-Content-Type-Options: nosniff`). |
| `http://localhost:8080/catalogo` | Fallback SPA a `index.html` (`200 OK` sin errores 404 al recargar). |
| `http://localhost:8080/up` | Healthcheck de Laravel vía FastCGI (`200 OK`). |
| `http://localhost:8080/api/auth/me` | Rechazo JSON `401 Unauthorized` (sin token Bearer). |

Para exponer una URL pública temporal durante validación externa desde un entorno local, se puede utilizar un túnel HTTPS (por ejemplo `cloudflared tunnel --url http://localhost:8080`) o colocar un proxy inverso TLS (Nginx/Caddy) frente a `APP_PORT` en un VPS.

### Detener el entorno de pruebas
```powershell
docker compose -f compose.prod.yaml --env-file .env.prod down
```

## Variables (`.env`)
Ver `.env.example`. Los `DB_*` deben coincidir con los de `backend/.env`. Si clonaste los repos con otros nombres de carpeta, ajusta `BACKEND_PATH` y `FRONTEND_PATH`.
