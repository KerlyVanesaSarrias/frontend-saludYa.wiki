# Decisiones Técnicas (ADR) — SaludYa

Este documento registra las decisiones arquitectónicas y tecnológicas tomadas durante el desarrollo del proyecto, con su justificación.

---

## ADR-01: Lenguaje de programación — TypeScript

**Decisión:** Usar TypeScript como lenguaje principal en frontend y backend.

**Justificación:**
- Tipado estático que permite detectar errores en tiempo de compilación antes del despliegue.
- Soporte nativo en Angular y NestJS, los frameworks seleccionados.
- Facilita el mantenimiento y la refactorización del código al escalar el proyecto.
- Mejora la documentación implícita del código mediante interfaces y tipos.

---

## ADR-02: Framework de frontend — Angular 21

**Decisión:** Desarrollar el frontend con Angular en su versión 21.

**Justificación:**
- Arquitectura basada en componentes standalone con TypeScript nativo.
- Sistema de inyección de dependencias robusto para servicios singleton.
- HttpClient integrado con soporte para interceptores (útil para inyección automática del JWT).
- Angular Router con guards para protección declarativa de rutas.
- Ecosistema maduro con documentación extensa.

---

## ADR-03: Framework de backend — NestJS

**Decisión:** Desarrollar el backend con NestJS.

**Justificación:**
- Arquitectura modular que separa claramente `auth`, `users` y `appointments`.
- Integración nativa con TypeORM, Passport y Swagger.
- Decoradores que simplifican la definición de controladores y guards.
- Sigue convenciones similares a Angular (inyección de dependencias, módulos), lo que reduce la curva de aprendizaje para el equipo.

---

## ADR-04: Base de datos — PostgreSQL + TypeORM

**Decisión:** Usar PostgreSQL como sistema de gestión de base de datos, con TypeORM como ORM.

**Justificación:**
- PostgreSQL ofrece robustez, soporte para transacciones ACID y manejo eficiente de datos relacionales.
- TypeORM permite definir entidades como clases TypeScript, generando las tablas automáticamente con `synchronize: true` en desarrollo.
- Ampliamente soportado en plataformas de despliegue cloud (Render, Railway, Supabase).

---

## ADR-05: Autenticación — JWT con Passport.js

**Decisión:** Implementar autenticación con JSON Web Tokens, manejados mediante la estrategia Passport-JWT en NestJS.

**Justificación:**
- JWT es stateless: el servidor no necesita almacenar sesiones, lo que facilita el escalado horizontal.
- El payload del token incluye el `id` y el `rol` del usuario, permitiendo autorización basada en roles sin consultas adicionales a la base de datos.
- Passport-JWT es el estándar en el ecosistema NestJS y tiene soporte oficial.

**Nota:** Las contraseñas se hashean con **bcrypt** antes de almacenarse, usando un salt factor de 10.

---

## ADR-06: Componentes standalone (Angular)

**Decisión:** Usar componentes standalone en lugar del patrón tradicional NgModule.

**Justificación:**
- Introducido como estándar en Angular 17+, reduce el boilerplate al eliminar los archivos de módulo.
- Cada componente declara sus propias dependencias (imports), mejorando el tree-shaking en producción.
- Facilita la carga lazy de rutas con `loadComponent()`, optimizando el tiempo de carga inicial.

---

## ADR-07: ChangeDetection.OnPush en componentes de listas

**Decisión:** Usar `ChangeDetectionStrategy.OnPush` en `CitasComponent`.

**Justificación:**
- Las listas de citas pueden contener muchos elementos. Con la estrategia por defecto, Angular re-renderiza el componente en cada evento del DOM.
- Con `OnPush`, Angular solo re-renderiza cuando cambia una referencia de objeto (`@Input`) o se dispara `cdr.detectChanges()` manualmente.
- Se combinó con llamadas explícitas a `ChangeDetectorRef.detectChanges()` después de cada operación asíncrona.

---

## ADR-08: Despliegue — Render (backend) + Docker/Nginx (frontend)

**Decisión:** Desplegar el backend en Render y el frontend en un contenedor Docker con Nginx.

**Justificación:**
- **Render** ofrece despliegue gratuito para aplicaciones Node.js con conexión a PostgreSQL administrado, adecuado para el contexto académico del proyecto.
- **Docker + Nginx** para el frontend permite un despliegue reproducible y ligero: la imagen de Nginx sirve los archivos estáticos compilados de Angular con mínimo overhead.
- El Dockerfile usa multi-stage build: primera etapa compila con Node, segunda etapa sirve con Nginx Alpine, reduciendo el tamaño final de la imagen.

---

## ADR-09: Notificaciones visuales — BehaviorSubject vs Signal

**Decisión:** Usar `BehaviorSubject` de RxJS para el `ToastService` en lugar de Angular Signals.

**Justificación:**
- El patrón BehaviorSubject + Observable es más familiar en la versión de Angular utilizada (21).
- El componente `ToastComponent` se suscribe al observable y reacciona a los cambios de estado.
- Signals de Angular están disponibles pero se reservaron para futuros refactors cuando el equipo tenga más experiencia con ellos.