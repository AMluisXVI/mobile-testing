# 📱 Mobile Testing — Urban Lunch

**TripleTen QA Engineering Bootcamp**
👤 Luis Manco

[![Mobile Testing](https://img.shields.io/badge/Mobile-Android%20%7C%20Emulator-2E5FA3?style=flat-square)](./)
[![Status](https://img.shields.io/badge/Status-Complete-green?style=flat-square)](./)
[![Checks](https://img.shields.io/badge/Checks-34-blue?style=flat-square)](./)
[![Pass Rate](https://img.shields.io/badge/Pass%20Rate-88%25-green?style=flat-square)](./)
[![Bugs](https://img.shields.io/badge/Bugs%20Found-4-red?style=flat-square)](./)

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

---

## 🇺🇸 English

### Project Description

This project covers functional testing of **Urban Lunch** — a food-ordering native Android app. Tests were designed from scratch and executed on an Android emulator via Android Studio, covering the full user journey from map pickup point selection to order completion. 4 defects were identified, 3 of them high-impact.

### Test Environment

| Field | Value |
|---|---|
| Application | Urban Lunch (native Android) |
| Device | Android emulator (Android Studio AVD) |
| OS | Android (emulated via Android Studio) |
| Testing Type | Functional checklist — manual |
| Test Design | Black-box functional testing, edge cases |

### Test Coverage — 5 Functional Groups

| Group | Area | Checks | ✅ Passed | ❌ Failed |
|---|---|---|---|---|
| 1 | Map & Pickup Point Selection | 4 | 4 | 0 |
| 2 | Dish List Screen | 9 | 8 | 1 |
| 3 | Order Confirmation Screen | 5 | 3 | 2 |
| 4 | Order Tracking & Completion | 8 | 8 | 0 |
| 5 | Edge Cases, Permissions & Performance | 8 | 7 | 1 |
| **Total** | | **34** | **30** | **4** |

**Overall pass rate: 88%**

### Bug Reports

| Bug ID | Title | Severity | Group |
|---|---|---|---|
| UL-1 | 'Next' button is not disabled when no dishes are in the order list | Major | 2 |
| UL-2 | Order confirmation screen does not display the estimated delivery time | Major | 3 |
| UL-3 | Total amount calculation is incorrect — delivery fee not included | Major | 3 |
| UL-4 | App crashes completely when geolocation permission is denied | Critical | 5 |

> 1 Critical bug · 3 Major bugs — all documented with device environment, steps to reproduce, expected vs. actual behavior.

Full Jira exports included in this repository.

### Key Mobile Testing Concepts Applied

| Concept | Applied To |
|---|---|
| Permission behavior | Geolocation grant/deny — UL-4 |
| Timer-driven transitions | 'Order ready' and 'Order delivered' screens |
| Map load performance | Pickup point load time ≤ 3 seconds |
| Screen transition smoothness | All transitions ≤ 1 second |
| Stock/quantity constraints | '+' disabled when out of stock, no negative quantities |
| Cross-device compatibility | Verified across different screen resolutions |

### Project Files

| File | Description |
|---|---|
| `test-cases/Luis_Manco_Sprint6_Mobile_Testing_v1.xlsx` | Full bilingual workbook: theory summary, 34-item checklist (EN/ES), pass/fail results |
| `evidence/bug-reports/Urban_Lunch_bugs_jira.doc` | Jira export — UL-xx bug reports (Urban Lunch app) |
| `evidence/bug-reports/Mobile_tests_bugs_jira.doc` | Jira export — MT-xx bug reports (supplementary mobile tests) |

### Skills Demonstrated

- ✅ Setting up and managing Android Virtual Devices (AVD) in Android Studio
- ✅ Functional checklist design from requirements for a native mobile app
- ✅ Mobile-specific test coverage: permissions, timers, map load, transitions
- ✅ Identifying critical UX failures (app crash on permission denial)
- ✅ Calculating and validating business logic (order total + delivery fee)
- ✅ Structured Jira bug reporting with device/OS environment details

### Tools Used

| Tool | Purpose |
|---|---|
| Android Studio | Create and manage AVD, install APK, inspect Logcat |
| Android Emulator (AVD) | Test execution environment |
| Jira | Bug tracking and defect reporting |
| Urban Lunch (Android APK) | Application under test |

---

## 🇪🇸 Español

### Descripción del Proyecto

Este proyecto cubre las pruebas funcionales de **Urban Lunch** — una aplicación Android nativa para pedidos de comida. Las pruebas fueron diseñadas desde cero y ejecutadas en un emulador Android con Android Studio, cubriendo el flujo completo del usuario desde la selección del punto de recogida hasta la finalización del pedido. Se identificaron 4 defectos, 3 de alto impacto.

### Entorno de Prueba

| Campo | Valor |
|---|---|
| Aplicación | Urban Lunch (Android nativo) |
| Dispositivo | Emulador Android (Android Studio AVD) |
| Sistema operativo | Android (emulado con Android Studio) |
| Tipo de prueba | Checklist funcional — manual |
| Diseño de prueba | Pruebas funcionales de caja negra, casos límite |

### Cobertura de Pruebas — 5 Grupos Funcionales

| Grupo | Área | Verificaciones | ✅ Aprobadas | ❌ Fallidas |
|---|---|---|---|---|
| 1 | Mapa y selección de punto de recogida | 4 | 4 | 0 |
| 2 | Pantalla de lista de platillos | 9 | 8 | 1 |
| 3 | Pantalla de confirmación del pedido | 5 | 3 | 2 |
| 4 | Seguimiento y finalización del pedido | 8 | 8 | 0 |
| 5 | Casos límite, permisos y rendimiento | 8 | 7 | 1 |
| **Total** | | **34** | **30** | **4** |

**Tasa de aprobación general: 88%**

### Informes de Error

| ID | Título | Severidad | Grupo |
|---|---|---|---|
| UL-1 | El botón 'Siguiente' no se deshabilita cuando no hay platillos en el pedido | Grave | 2 |
| UL-2 | La pantalla de confirmación no muestra el tiempo estimado de entrega | Grave | 3 |
| UL-3 | El cálculo del importe total es incorrecto — no incluye la tarifa de envío | Grave | 3 |
| UL-4 | La app se cierra completamente al denegar el permiso de geolocalización | Crítico | 5 |

> 1 error crítico · 3 errores graves — todos documentados con entorno, pasos de reproducción y resultado esperado vs. actual.

### Archivos del Proyecto

| Archivo | Descripción |
|---|---|
| `test-cases/Luis_Manco_Sprint6_Mobile_Testing_v1.xlsx` | Libro completo bilingüe: resumen teórico, checklist de 34 ítems (EN/ES), resultados |
| `evidence/bug-reports/Urban_Lunch_bugs_jira.doc` | Exportación Jira — errores UL-xx (app Urban Lunch) |
| `evidence/bug-reports/Mobile_tests_bugs_jira.doc` | Exportación Jira — errores MT-xx (pruebas móviles complementarias) |

### Habilidades Demostradas

- ✅ Configuración y gestión de dispositivos virtuales Android (AVD) en Android Studio
- ✅ Diseño de checklist funcional desde cero para app móvil nativa
- ✅ Cobertura específica para móvil: permisos, temporizadores, carga del mapa, transiciones
- ✅ Identificación de fallos críticos de UX (crash al denegar permiso)
- ✅ Validación de lógica de negocio (cálculo de total + tarifa de envío)
- ✅ Registro estructurado de bugs en Jira con detalles de dispositivo y SO

---

> 📚 Project developed as part of the **TripleTen QA Engineering Bootcamp**
