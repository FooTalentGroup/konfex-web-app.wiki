# 🤝 Acuerdos de Trabajo del Equipo (Team Agreements)

Esta página define nuestros estándares de calidad y flujo de trabajo. Todo el equipo se compromete a seguir estos lineamientos para mantener la salud del proyecto.

---

## ✅ Definition of Done (DoD)
*¿Cuándo damos por terminada una Historia de Usuario?*

Para mover una tarea a la columna **DONE**, debe cumplir obligatoriamente con los siguientes puntos:

### 1. Integración Técnica (Frontend + Backend)
- [ ] **End-to-End Real:** El Frontend consume datos reales del Backend (API). No se aceptan *mocks* o datos "hardcodeados" en la versión final.
- [ ] **Ambiente de Pruebas:** La funcionalidad está desplegada y verificada en el entorno de **QA/Staging**.
- [ ] **Manejo de Errores (Unhappy Path):** La aplicación maneja correctamente los errores (ej: error 500, sin internet, datos inválidos) mostrando feedback al usuario.

### 2. Calidad de Código
- [ ] **Code Review:** El Pull Request (PR) ha sido aprobado por al menos 1 desarrollador.
- [ ] **Limpieza:** Código libre de `console.log`, comentarios innecesarios o código muerto.
- [ ] **Merge:** El código ha sido integrado a la rama principal (`develop` o `main`) sin conflictos.

### 3. QA & Validación
- [ ] **Pruebas Unitarias:** Tests unitarios creados y pasando (si aplica).
- [ ] **Aceptación Visual:** El Product Owner/QA ha validado la funcionalidad en el ambiente de pruebas.

---

## 🚦 Definition of Ready (DoR)
*¿Qué necesita una Historia para entrar al Sprint?*

Como equipo, no aceptaremos trabajar en una historia si no cumple con:

1. **Formato Estándar:** Redactada como *"Como [usuario], quiero [acción], para [beneficio]"*.
2. **Criterios de Aceptación:** Lista clara de condiciones funcionales (Happy & Unhappy paths).
3. **Diseño UI/UX:** Maquetas (Figma/Adobe XD) adjuntas o linkeadas, incluyendo versiones Mobile/Desktop si aplica.
4. **Dependencias Claras:** Sabemos si necesitamos acceso a una API externa o credenciales específicas.

---

## 🌿 Flujo de Git (Git Workflow)

Nuestra convención para nombrar ramas es:

| Tipo | Prefijo | Ejemplo |
| :--- | :--- | :--- |
| Nueva Funcionalidad | `feature/` | `feature/login-usuario` |
| Corrección de Bug | `bugfix/` | `bugfix/boton-roto` |
| Hotfix (Urgente Prod) | `hotfix/` | `hotfix/crash-produccion` |

**Reglas de Oro:**
* Nunca hacer commit directo a `main` o `develop`.
* Títulos de Pull Requests deben incluir el ID del ticket (ej.: `[número de tarjeta] Creación de Login`).

---

## 📅 Ceremonias

| Evento | Cuándo | Objetivo |
| :--- | :--- | :--- |
| **Daily** | Lunes a Viernes (10:00 AM) | Sincronización y Bloqueos |
| **Sprint Planning** | Lunes (Inicio de Sprint) | Definir el objetivo y tareas |
| **Review & Demo** | Viernes (Fin de Sprint) | Mostrar el trabajo terminado |
| **Retrospectiva** | Viernes (Fin de Sprint) | Mejora continua del equipo |