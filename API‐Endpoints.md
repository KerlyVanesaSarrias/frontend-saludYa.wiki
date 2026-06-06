# Documentación de la API — SaludYa

**Base URL producción:** `https://backend-saludya.onrender.com/api`  
**Base URL local:** `http://localhost:3000/api`

Todos los endpoints usan el prefijo `/api` configurado globalmente en `main.ts`.  
En la versión actual, los endpoints **no requieren JWT** (el guard de autenticación no está aplicado en los controladores). La autenticación se maneja en el cliente con el token almacenado en localStorage.

---

## Autenticación — `/api/auth`

### `POST /api/auth/login`

Autentica al usuario y retorna un JWT.

**Request body:**
```json
{
  "email": "paciente@ejemplo.com",
  "password": "contraseña123"
}
```

**Respuesta 200 OK:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOjUsImVtYWlsIjoiYW5hQGVqZW1wbG8uY29tIiwicm9sIjoicGFjaWVudGUiLCJpYXQiOjE3MTcwMDAwMDB9.XXXXX"
}
```

**Respuesta 401 Unauthorized:**
```json
{
  "statusCode": 401,
  "message": "Credenciales inválidas"
}
```

> **Payload del JWT:** `{ sub: number, email: string, rol: "paciente" | "medico", iat: number }`

---

## Usuarios — `/api/users`

### `POST /api/users/register`

Registra un nuevo usuario. Hashea la contraseña con bcrypt (salt 10) antes de guardarla.

**Request body:**
```json
{
  "nombre": "Ana María Gómez",
  "email": "ana@ejemplo.com",
  "password": "contraseña123",
  "rol": "paciente"
}
```

**Respuesta 201 Created:** objeto del usuario creado (sin contraseña).

**Respuesta 400 Bad Request:**
```json
{ "statusCode": 400, "message": "El correo ya está registrado" }
```

---

### `GET /api/users`

Retorna todos los usuarios registrados.

**Respuesta 200 OK:** arreglo de objetos usuario.

---

### `GET /api/users/:id`

Retorna los datos de un usuario por su ID.

**Respuesta 200 OK:**
```json
{
  "id": 5,
  "nombre": "Ana María Gómez",
  "email": "ana@ejemplo.com",
  "telefono": "3001234567",
  "documento": "1234567890",
  "rol": "paciente",
  "createdAt": "2026-05-01T14:30:00.000Z"
}
```

---

### `PUT /api/users/:id`

Actualiza parcialmente los datos de un usuario.

**Request body** (todos los campos son opcionales):
```json
{
  "nombre": "Ana María Gómez López",
  "email": "nueva@ejemplo.com",
  "documento": "0987654321",
  "telefono": "3109876543"
}
```

**Respuesta 200 OK:** objeto del usuario con datos actualizados.

---

## Citas — `/api/appointments`

### `GET /api/appointments`

Retorna todas las citas almacenadas en la base de datos.

**Respuesta 200 OK:**
```json
[
  {
    "id": 12,
    "especialidad": "Odontología",
    "fecha": "2026-07-15",
    "hora": "10:00 AM",
    "medico": "Dr. Juan Pérez",
    "sede": "Sede Centro",
    "observaciones": "Primera consulta",
    "estado": "Pendiente"
  },
  {
    "id": 8,
    "especialidad": "General",
    "fecha": "2026-06-01",
    "hora": "9:00 AM",
    "medico": "Dra. María Gómez",
    "sede": "Sede Norte",
    "observaciones": "",
    "estado": "Completada"
  }
]
```

---

### `POST /api/appointments`

Crea y persiste una nueva cita en PostgreSQL.

**Request body:**
```json
{
  "especialidad": "Odontología",
  "fecha": "2026-07-15",
  "hora": "10:00 AM",
  "medico": "Dr. Juan Pérez",
  "sede": "Sede Centro",
  "observaciones": "Primera consulta"
}
```

**Respuesta 201 Created:**
```json
{
  "id": 13,
  "especialidad": "Odontología",
  "fecha": "2026-07-15",
  "hora": "10:00 AM",
  "medico": "Dr. Juan Pérez",
  "sede": "Sede Centro",
  "observaciones": "Primera consulta",
  "estado": "Pendiente"
}
```

---

### `PUT /api/appointments/:id`

Actualiza parcialmente una cita existente.

**Caso 1 — Cancelar:**
```json
{ "estado": "Cancelada" }
```

**Caso 2 — Reagendar:**
```json
{ "fecha": "2026-07-22", "hora": "14:00", "estado": "Pendiente" }
```

**Respuesta 200 OK:** objeto de la cita actualizada.

**Respuesta 404 Not Found:**
```json
{ "statusCode": 404, "message": "Cita #13 no encontrada" }
```

---

### `DELETE /api/appointments/:id`

Elimina una cita de forma permanente.

**Respuesta 200 OK:**
```json
{ "deleted": true }
```