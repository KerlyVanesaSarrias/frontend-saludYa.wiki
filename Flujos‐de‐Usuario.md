# Flujos de Usuario — SaludYa

## Flujo del Paciente

### 1. Registro e inicio de sesión

```
Accede a /login
    │
    ├─► ¿Tiene cuenta?
    │         │ NO
    │         ▼
    │   Hace clic en "Registrarse" → /register
    │   Ingresa: nombre, email, contraseña, rol
    │   POST /api/users/register
    │   Redirige a /login con mensaje de éxito
    │
    │ SÍ
    ▼
Ingresa email + contraseña
POST /api/auth/login
    │
    ├─► Error → muestra mensaje de credenciales inválidas
    │
    └─► Éxito → guarda JWT en localStorage
                 Navega a /home/perfil
```

---

### 2. Consulta y actualización de perfil

```
/home/perfil
    │
    ▼
ngOnInit: extrae ID del JWT → GET /api/users/:id
    │
Muestra formulario con: nombre, email, documento, teléfono
    │
Usuario edita campos → clic en "Actualizar"
    │
Validación: todos los campos requeridos
    │
PUT /api/users/:id
    │
    ├─► Error → muestra mensaje de error
    └─► Éxito → muestra "Datos actualizados correctamente" por 3s
```

---

### 3. Agendar una cita

```
/home/agendar
    │
Usuario selecciona:
  - Especialidad (Odontología / Periodoncia / General)
  - Fecha
  - Observaciones (opcional)
    │
Clic en "Buscar disponibilidad"
    │
Sistema genera horarios disponibles 7AM-6PM
con médico y sede asignados a esa especialidad
    │
Usuario selecciona un horario
    │
POST /api/appointments
    │
    ├─► Error → "Error de conexión: No se pudo persistir la cita"
    └─► Éxito → "¡Cita agendada con éxito en SaludYa!"
                 Formulario se limpia después de 2s
```

---

### 4. Gestionar citas (Mis Citas)

```
/home/citas
    │
ngOnInit: GET /api/appointments
    │
Sistema clasifica citas por estado:
  - Pendientes (fecha futura)
  - Completadas (fecha ya pasó → actualización automática)
  - Canceladas
    │
    ├─► Buscar: filtra en tiempo real por especialidad o médico
    │
    ├─► Ver detalle: muestra modal con información completa
    │
    ├─► Cancelar cita (solo Pendientes):
    │       Confirmación → PUT /api/appointments/:id { estado: 'Cancelada' }
    │       Recarga la lista
    │
    └─► Reagendar cita (solo Pendientes):
            Usuario selecciona nueva fecha y hora
            Validaciones: fecha no pasada, hora 7AM-6PM
            PUT /api/appointments/:id { fecha, hora, estado: 'Pendiente' }
            Toast de éxito → recarga la lista
```

---

## Flujo del Médico

```
Login con rol 'medico'
    │
JWT contiene { sub: id, rol: 'medico' }
    │
SidebarComponent muestra opción "Citas Médico"
    │
/home/citas-medico
    │
Visualiza lista de citas asignadas:
  - Nombre del paciente
  - Especialidad, fecha, hora, sede
  - Estado (Confirmada / Pendiente / Cancelada)
```

> **Nota:** Actualmente la vista del médico muestra datos estáticos de demostración. La integración con el backend está pendiente de implementación.

---

## Flujo de cierre de sesión

```
Usuario hace clic en "Cerrar sesión" (Sidebar)
    │
AuthService.logout()
    │
Elimina 'token' de localStorage
    │
Router navega a /login
    │
AuthGuard bloquea el acceso a /home si se intenta regresar
```