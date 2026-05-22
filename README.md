# 🔍 DojoSearch · Codebase QA, Auditing & Bug-Fixing Assignment

<p align="center">
  <img src="https://img.shields.io/badge/Role-QA_%26_Bug_Fixing-FF5722?style=for-the-badge" alt="QA Role" />
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/Workflow-Pull_Requests-047857?style=for-the-badge&logo=github&logoColor=white" alt="PRs" />
  <img src="https://img.shields.io/badge/Academic-1º_DAW_STUCOM-10B981?style=for-the-badge" alt="STUCOM" />
</p>

> ⚠️ **Academic Context & Project Attribution Notice:**
> The base web application (*DojoSearch - Martial Arts Event Discovery Platform*) was provided as an **evaluative QA and codebase debugging assignment** for the **1st year of Web Application Development (DAW)** at **STUCOM Pelai** (Barcelona) within module MP0487.
> 
> My contribution in this repository centered on **code inspection, debugging rendering inconsistencies, and resolving defect tickets through pull requests**.

---

## 📌 Overview / Descripción General

### 🇬🇧 English
This repository documents a software testing and debugging laboratory. The assignment involved auditing a martial arts seminar management platform to detect data inconsistency defects in dynamic views and patching the query mapping logic.

### 🇪🇸 Español
Práctica de depuración y aseguramiento de calidad de software orientada a la detección y resolución de inconsistencias de datos en vistas dinámicas para una plataforma de seminarios de artes marciales.

---

## 🛠️ Resolved Issues & Pull Requests

### 🐛 Issue #1 / Pull Request #2:
- **Title:** `ubicación field shows incorrect data in event details view`
- **Defect Diagnosis:** The event details template was binding to an outdated location identifier key from the query result set, causing mismatched or empty venue information.
- **Resolution:** Corrected SQL column aliasing and updated view property binding in `EventController.php` and the detail modal template.
- **Validation:** Confirmed correct venue, address, and coordinates rendering for all seeded events.

---

## 📄 License

Distributed under the **MIT License**.
