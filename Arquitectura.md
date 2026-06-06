# Arquitectura del Sistema — SaludYa

## Visión general

SaludYa sigue una **arquitectura cliente-servidor desacoplada** con comunicación mediante API REST y autenticación basada en JWT. Los tres componentes principales son independientes entre sí y se comunican exclusivamente a través de HTTP.

```
┌─────────────────────────────────────────────────────────────┐
│               CLIENTE — Angular 21 (SPA)                    │
│                                                             │
│   /login  /register  /home/perfil  /home/agendar           │
│   /home/citas  /home/citas-medico                          │
│                                                             │
│   AuthService  CitaService  UsersService  ToastService      │
└────────────────────────┬────────────────────────────────────┘
                         │  HTTPS + JWT en header Authorization
                         │  Content-Type: application/json
                         ▼
┌─────────────────────────────────────────────────────────────┐
│               SERVIDOR — NestJS (API REST)                  │
│                                                             │
│   AuthModule          UsersModule       AppointmentsModule  │
│   POST /auth/login    GET  /users/:id   GET  /appointments  │
│                       PUT  /users/:id   POST /appointments  │
│                       POST /users/reg.  PUT  /appointments/:id│
│                                                             │
│   JwtGuard — verifica token en todos los endpoints privados │
└────────────────────────┬────────────────────────────────────┘
                         │  TypeORM — SQL queries
                         ▼
┌─────────────────────────────────────────────────────────────┐
│               BASE DE DATOS — PostgreSQL                    │
│                                                             │
│   Tabla: users          Tabla: appointments                 │
│   id, nombre, email,    id, paciente_id (FK), medico,      │
│   password, rol,        especialidad, fecha, hora,          │
│   documento, telefono   sede, observaciones, estado        │
└─────────────────────────────────────────────────────────────┘
```

---

## Capas del frontend

### 1. Features (Módulos de funcionalidad)
Cada feature encapsula sus propios componentes, templates y estilos:

| Feature | Componentes | Responsabilidad |
|---|---|---|
| `auth` | LoginComponent, RegisterComponent | Autenticación del usuario |
| `home` | PerfilComponent, AgendarComponent, CitasComponent, CitasMedicoComponent | Funcionalidades principales |
| `components` | SidebarComponent | Navegación compartida |

### 2. Core (Servicios e infraestructura)
Servicios singleton disponibles en toda la aplicación:

| Servicio | Responsabilidad |
|---|---|
| `AuthService` | Login, registro, logout, extracción de datos del JWT |
| `CitaService` | CRUD de citas contra `/api/appointments` |
| `UsersService` | Consulta y actualización del perfil |
| `ToastService` | Notificaciones visuales no bloqueantes |
| `AuthGuard` | Protección de rutas privadas |

### 3. Shared
Componentes reutilizables entre features: `ToastComponent`.

---

## Flujo de autenticación

```
Usuario ingresa email + password
        │
        ▼
LoginComponent → AuthService.login()
        │
        ▼
POST /api/auth/login
        │
  Backend valida credenciales
  bcrypt.compare(password, hash)
        │
        ▼
  Genera JWT con { sub: id, rol: 'paciente' }
        │
        ▼
Frontend almacena token en localStorage
        │
        ▼
Router navega a /home/perfil
        │
  En cada petición siguiente:
  HttpClient incluye: Authorization: Bearer <token>
```

---

## Decisiones de diseño

- **Componentes standalone (Angular 21):** Cada componente declara sus propias dependencias, sin módulos NgModule. Reduce el boilerplate y mejora el tree-shaking.
- **ChangeDetection.OnPush:** Los componentes de citas usan detección de cambios por referencia para optimizar el rendimiento al manejar listas grandes.
- **BehaviorSubject para Toast:** Patrón observable permite que cualquier componente dispare notificaciones sin acoplarse directamente al componente visual.
- **JWT en localStorage:** Decisión pragmática para el contexto académico. En producción real se recomendaría usar HttpOnly cookies para mayor seguridad.