# Guía de Contribución — SaludYa

## Convenciones de ramas (Git Flow simplificado)

| Rama | Propósito |
|---|---|
| `main` | Código estable en producción |
| `develop` | Integración de nuevas funcionalidades |
| `feat/nombre-feature` | Desarrollo de una funcionalidad nueva |
| `fix/descripcion-bug` | Corrección de errores |
| `docs/descripcion` | Cambios solo de documentación |

**Ejemplo:**
```bash
git checkout -b feat/notificaciones-email
git checkout -b fix/reagendar-validacion-hora
```

---

## Convenciones de commits (Conventional Commits)

Formato: `tipo(scope): descripción en presente`

| Tipo | Uso |
|---|---|
| `feat` | Nueva funcionalidad |
| `fix` | Corrección de bug |
| `docs` | Cambios en documentación |
| `refactor` | Refactorización sin cambio de comportamiento |
| `test` | Agregar o modificar pruebas |
| `chore` | Tareas de mantenimiento (dependencias, configuración) |

**Ejemplos:**
```
feat(appointments): agregar endpoint de disponibilidad real por médico
fix(auth): corregir extracción de rol desde JWT cuando token expira
docs(readme): actualizar instrucciones de instalación local
refactor(citas): extraer lógica de ordenamiento a función pura
```

---

## Flujo de trabajo para contribuir

```bash
# 1. Crear rama desde develop
git checkout develop
git pull origin develop
git checkout -b feat/mi-nueva-feature

# 2. Desarrollar y hacer commits descriptivos
git add src/app/features/...
git commit -m "feat(feature): descripción del cambio"

# 3. Subir la rama
git push origin feat/mi-nueva-feature

# 4. Abrir Pull Request hacia develop en GitHub
# 5. Esperar revisión de al menos un compañero de equipo
# 6. Merge a develop tras aprobación
```

---

## Estándares de código

- **Formateo:** Prettier con la configuración del `.prettierrc` del repositorio.
- **Linting:** TSLint / ESLint según configuración del proyecto.
- **Documentación:** JSDoc en todos los servicios y funciones públicas.
- **Naming:** camelCase para variables y funciones, PascalCase para clases e interfaces.

Ejecutar antes de hacer commit:
```bash
npm run format   # Prettier
npm test         # Vitest
```