# Contexto del Proyecto: gc-foto-app

Instrucciones permanentes para Antigravity / Gemini en este repositorio.

## 1. Datos Generales
- **Repositorio:** `gc-foto-app`
- **Stack detectado:** HTML/CSS/JS
- **Idioma:** Responder siempre en **español**.
- **Previsualización rápida (Codespaces / local):**
  ```bash
  python3 -m http.server 8000
  ```

---

## Flujo Híbrido (PC Local + GitHub Codespaces)

Este repositorio está preparado para trabajarse de forma indistinta desde la **PC local** o desde **GitHub Codespaces** usando la extensión oficial de **Google Antigravity**.

### Protocolo de sesión
- **Al iniciar sesión** (cuando el usuario diga *"retomar"*, *"retomar sesión"* o similar):
  1. Verificar `git status` y sincronizar con `git pull --ff-only`.
  2. Leer `ESTADO.md` en la raíz del repositorio.
  3. Resumir brevemente en qué punto quedó el trabajo y proponer el primer paso pendiente.
- **Al finalizar o cambiar de máquina** (cuando el usuario diga *"handoff"*, *"cerrar sesión"* o similar):
  1. Actualizar `ESTADO.md` con la fecha, entorno usado, rama, resumen de cambios realizados, próximos pasos y posibles bloqueos.
  2. Revisar `git status` para confirmar que no queden archivos sin guardar ni temporales.
  3. Preparar o ejecutar `git add`, `git commit` y `git push` para dejar el repo sincronizado.

### Seguridad
- **Nunca** escribir contraseñas, API keys, tokens ni datos privados sensibles en `GEMINI.md` ni en `ESTADO.md`.
