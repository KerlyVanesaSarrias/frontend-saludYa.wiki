# Guía de Instalación Local — SaludYa

Esta guía explica cómo correr el sistema completo (frontend + backend + base de datos) en tu máquina local.

---

## Prerrequisitos

Instala las siguientes herramientas antes de comenzar:

| Herramienta | Versión mínima | Descarga |
|---|---|---|
| Node.js | v18+ | https://nodejs.org/ |
| npm | v9+ | Incluido con Node.js |
| PostgreSQL | v15+ | https://www.postgresql.org/download/ |
| Git | Cualquiera | https://git-scm.com/ |

---

## 1. Clonar los repositorios

```bash
# Frontend
git clone https://github.com/KerlyVanesaSarrias/frontend-saludYa.git

# Backend
git clone https://github.com/KerlyVanesaSarrias/backend-saludYa.git
```

---

## 2. Configurar el Backend

```bash
cd backend-saludYa
npm install
```

Crea el archivo `.env` en la raíz del backend:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=tu_contraseña_postgres
DB_NAME=saludya
JWT_SECRET=clave_secreta_muy_larga_y_segura
JWT_EXPIRES_IN=24h
PORT=3000
```

Crea la base de datos en PostgreSQL:

```sql
-- Conéctate a psql y ejecuta:
CREATE DATABASE saludya;
```

Inicia el backend en modo desarrollo:

```bash
npm run start:dev
```

Verifica que esté corriendo:
- API: `http://localhost:3000`
- Swagger: `http://localhost:3000/api/docs`

---

## 3. Configurar el Frontend

```bash
cd frontend-saludYa
npm install
```

Edita `src/environments/environment.ts` para apuntar al backend local:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
};
```

Inicia el frontend:

```bash
npm start
```

Abre el navegador en: **http://localhost:4200**

---

## 4. Verificar que todo funciona

1. Ve a `http://localhost:4200/register`
2. Crea un usuario con rol `paciente`
3. Inicia sesión en `http://localhost:4200/login`
4. Navega a **Agendar** y crea una cita
5. Verifica que la cita aparece en **Mis Citas**

---

## Solución de problemas comunes

| Problema | Solución |
|---|---|
| Error CORS en el frontend | Verifica que el backend tenga CORS habilitado para `http://localhost:4200` |
| `ECONNREFUSED` al llamar la API | Confirma que el backend está corriendo en el puerto 3000 |
| Error de conexión a PostgreSQL | Verifica usuario, contraseña y que el servicio PostgreSQL esté activo |
| Token expirado | Cierra sesión y vuelve a iniciarla para obtener un nuevo JWT |
| Puerto 4200 ocupado | Usa `ng serve --port 4201` y actualiza las reglas CORS del backend |

---

## Opción alternativa: Docker Compose

Si tienes Docker instalado, puedes levantar todo con un solo comando (requiere `docker-compose.yml` en el repositorio):

```bash
docker-compose up --build
```

Esto levantará:
- PostgreSQL en el puerto 5432
- Backend NestJS en el puerto 3000
- Frontend Angular/Nginx en el puerto 80