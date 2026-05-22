# 🔍 DojoSearch · Codebase QA, Auditing & Bug-Fixing Assignment

<p align="center">
  <img src="https://img.shields.io/badge/Role-QA_%26_Bug_Fixing-FF5722?style=for-the-badge" alt="QA Role" />
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Workflow-Pull_Requests-047857?style=for-the-badge&logo=github&logoColor=white" alt="PRs" />
  <img src="https://img.shields.io/badge/Academic-1º_DAW_STUCOM-10B981?style=for-the-badge" alt="STUCOM" />
</p>

> ⚠️ **Contexto Académico y Autoría:**
> La aplicación web (*DojoSearch - Plataforma de Seminarios de Artes Marciales*) fue facilitada como **práctica de aseguramiento de calidad y depuración** para el 1º curso de **Desarrollo de Aplicaciones Web (DAW)** en **STUCOM Pelai** (Barcelona), módulo MP0487.
> 
> Mi aportación se centró en la **auditoría de código, detección de fallos de renderizado dinámico y resolución de tickets mediante Pull Requests**.

---

## Descripción del Proyecto

Práctica de depuración y aseguramiento de calidad de software orientada a la detección y resolución de inconsistencias de datos en vistas dinámicas para una plataforma de seminarios de artes marciales.

---

## Incidencias Resueltas y Pull Requests

### 🐛 Issue #1 / Pull Request #2:
- **Título:** `ubicación field shows incorrect data in event details view`
- **Diagnóstico del Fallo:** La plantilla de detalle del evento utilizaba un identificador de localización desfasado del resultado de la consulta SQL, mostrando información incorrecta o vacía.
- **Resolución:** Se corrigió el alias de columna en SQL y se actualizó el enlace de propiedades en `EventController.php` y en la plantilla del modal de detalle.
- **Validación:** Confirmada la correcta presentación de sede, dirección y coordenadas en todos los eventos registrados.

---

## Licencia

Distribuido bajo la **Licencia MIT**.
