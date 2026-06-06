# Modelo de Datos — SaludYa

## Diagrama Entidad-Relación

```
┌──────────────────────────────┐
│           users              │
├──────────────────────────────┤
│ PK  id          INTEGER      │
│     nombre      VARCHAR(150) │
│     email       VARCHAR UNIQ │
│     password    VARCHAR      │
│     telefono    VARCHAR(20)  │
│     documento   VARCHAR(20)  │
│     rol         ENUM         │
│     createdAt   TIMESTAMP    │
└──────────────────────────────┘

┌──────────────────────────────┐
│         appointments         │
├──────────────────────────────┤
│ PK  id           INTEGER     │
│     especialidad VARCHAR     │
│     fecha        VARCHAR     │
│     hora         VARCHAR     │
│     medico       VARCHAR     │
│     sede         VARCHAR     │
│     observaciones TEXT NULL  │
│     estado       VARCHAR     │
│                  DEFAULT     │
│                  'Pendiente' │
└──────────────────────────────┘
```

> **Nota:** En la versión actual del sistema, la tabla `appointments` no tiene una clave foránea hacia `users`. El filtrado de citas por paciente se gestiona desde el frontend usando el JWT. Esta es una mejora pendiente para versiones futuras.

---

## Entidad `User` (`users`)

Definida en `src/users/entities/user.entity.ts`.

| Columna | Decorador TypeORM | Restricciones | Descripción |
|---|---|---|---|
| `id` | `@PrimaryGeneratedColumn()` | PK, AUTO INCREMENT | Identificador único |
| `nombre` | `@Column({ length: 150 })` | NOT NULL | Nombre completo del usuario |
| `email` | `@Column({ unique: true })` | NOT NULL, UNIQUE | Correo electrónico (usado para login) |
| `telefono` | `@Column({ length: 20, nullable: true })` | NULLABLE | Número de teléfono |
| `documento` | `@Column({ length: 20, nullable: true })` | NULLABLE | Número de documento de identidad |
| `password` | `@Column()` | NOT NULL | Hash bcrypt (salt factor 10) |
| `rol` | `@Column({ type: 'enum', enum: UserRole })` | DEFAULT `'paciente'` | Enum: `paciente` o `medico` |
| `createdAt` | `@CreateDateColumn()` | AUTO | Fecha y hora de registro |

**Enum `UserRole`:**
```typescript
enum UserRole {
  PACIENTE = 'paciente',
  MEDICO   = 'medico',
}
```

---

## Entidad `Appointment` (`appointments`)

Definida en `src/appointments/entities/appointment.entity.ts`.

| Columna | Decorador TypeORM | Restricciones | Descripción |
|---|---|---|---|
| `id` | `@PrimaryGeneratedColumn()` | PK, AUTO INCREMENT | Identificador único |
| `especialidad` | `@Column()` | NOT NULL | Especialidad médica (ej. "Odontología") |
| `fecha` | `@Column()` | NOT NULL | Fecha de la cita (string "YYYY-MM-DD") |
| `hora` | `@Column()` | NOT NULL | Hora de la cita (string, ej. "10:00 AM") |
| `medico` | `@Column()` | NOT NULL | Nombre del médico asignado |
| `sede` | `@Column()` | NOT NULL | Sede de atención (ej. "Sede Centro") |
| `observaciones` | `@Column({ nullable: true })` | NULLABLE | Notas adicionales del paciente |
| `estado` | `@Column({ default: 'Pendiente' })` | DEFAULT `'Pendiente'` | Estado de la cita |

**Estados posibles de `estado`:**

| Valor | Descripción |
|---|---|
| `Pendiente` | Cita agendada con fecha futura |
| `Completada` | La fecha/hora de la cita ya pasó (calculado en el frontend) |
| `Cancelada` | Cancelada manualmente por el paciente vía `PUT /api/appointments/:id` |
| `Confirmada` | Confirmada por el médico (vista médico, datos de demostración) |

---

## DTO de creación de cita (`CreateAppointmentDto`)

```typescript
class CreateAppointmentDto {
  especialidad: string;   // Requerido
  fecha: string;          // Requerido — formato YYYY-MM-DD
  hora: string;           // Requerido — formato "HH:MM AM/PM"
  medico: string;         // Requerido
  sede: string;           // Requerido
  observaciones?: string; // Opcional
  userId?: number;        // Opcional — reservado para relación futura con users
}
```