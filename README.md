<div align="center">

<img src=".github/readme/header.svg" width="100%" alt="Mobile Testing — Urban Lunch"/>

[![Mobile Testing](https://img.shields.io/badge/Mobile-Android%20%7C%20Emulator-2E5FA3?style=flat-square&labelColor=000000)](./) [![Status](https://img.shields.io/badge/Status-Complete-3fb950?style=flat-square&labelColor=000000)](./) [![Checks](https://img.shields.io/badge/Checks-34-58a6ff?style=flat-square&labelColor=000000)](./) [![Pass Rate](https://img.shields.io/badge/Pass%20Rate-88%25-3fb950?style=flat-square&labelColor=000000)](./) [![Bugs](https://img.shields.io/badge/Bugs%20Found-4-ff5f56?style=flat-square&labelColor=000000)](./)

</div>

🇺🇸 [English](#-english) · 🇪🇸 [Español](#-español)

<a id="-at-a-glance--en-resumen"></a>
<img src=".github/readme/s01.svg" width="100%" alt="At a glance · En resumen"/>

| Field · Campo | Detail · Detalle |
|---|---|
| **Type · Tipo** | Manual mobile testing (Android) · Pruebas móviles manuales (Android) |
| **Context · Contexto** | TripleTen QA Engineering bootcamp, Sprint 6 |
| **Tools · Herramientas** | Android Studio emulator (AVD), Jira, Excel |
| **Scope · Alcance** | 34 functional checks in 5 groups · 34 comprobaciones funcionales en 5 grupos |
| **Result · Resultado** | 4 bugs (1 critical crash), 88% pass rate · 4 bugs (1 cierre crítico), 88% de aprobación |
| **Skills · Habilidades** | Mobile test design, permissions and edge cases, severity assessment, bug reporting · Diseño de pruebas móviles, permisos y casos límite, severidad, reporte de bugs |

<a id="-english"></a>
<img src=".github/readme/s02.svg" width="100%" alt="English"/>


### The Problem

**Urban Lunch** was a food-ordering Android app. It looked fine on the surface — map, dish list, order tracking. But mobile apps have failure modes that web apps don't.

What happens when the user denies geolocation? Most apps handle it gracefully. Urban Lunch **crashed completely** — UL-4, Critical severity.

What happens when the order total is calculated? The delivery fee was missing from the sum — UL-3, Major. Users see one price and pay another.

These aren't UI pixel issues. They're **mobile-specific failures** — permissions, timers, business logic — that only appear when you test on a real device (or emulator) with a real user flow.

### Why This Matters

Mobile testing is not "web testing on a smaller screen." It's a different discipline:

| Concept | Why It's Different |
|---|---|
| **Permissions** | Geolocation grant/deny can crash the app if not handled (UL-4) |
| **Timer-driven transitions** | Screens that auto-advance after X seconds need precise timing validation |
| **Map load performance** | On a real device, map load time matters. >3 seconds and users leave. |
| **Screen transitions** | Animations need to be smooth — choppy transitions feel broken. |
| **Stock/quantity constraints** | The '+' button must disable when out of stock. On mobile, this is a touch target, not a mouse click. |

4 bugs. 3 high-impact. One critical crash. That's the gap that mobile-specific testing covers.

### The Approach — Scope & Cuts

I designed and executed **34 functional checks** across **5 groups** on an Android emulator (Android Studio AVD):

| Group | Area | Checks | ✅ | ❌ |
|---|---|---|---|---|
| 1 | Map & Pickup Point Selection | 4 | 4 | 0 |
| 2 | Dish List Screen | 9 | 8 | 1 |
| 3 | Order Confirmation Screen | 5 | 3 | 2 |
| 4 | Order Tracking & Completion | 8 | 8 | 0 |
| 5 | Edge Cases, Permissions & Performance | 8 | 7 | 1 |
| **Total** | | **34** | **30** | **4** |

**Pass rate: 88%** — 4 bugs found, 3 high-impact.

**What was cut:**
- No automation — first mobile cycle is manual to understand the app's behavior
- No iOS — Android only (the target platform)
- No cross-device matrix — tested on one AVD configuration (but documented resolution and OS version)
- No performance testing — functional validation was the priority

> 34 checks, 4 bugs. The pass rate looks good (88%), but 1 of those bugs was a critical crash. That's the one that matters.

### Tools — Chosen by Need

| Tool | Why, Not Just What |
|---|---|
| **Android Studio + AVD** | The official Android emulator. Chosen because it's the standard tool for Android testing — no third-party emulators. |
| **Android Emulator (AVD)** | Simulates a real device without needing physical hardware. Configurable screen size, OS version, and permissions. |
| **Jira** | The team used it. 4 bugs tracked with device/OS environment details. |
| **Excel / Google Sheets** | Portable checklist. 34 items, bilingual EN/ES. |

Android Studio was chosen because the app was built for Android. No cross-platform framework — just the native Android emulator with the real APK.

### How It Was Broken Down

5 independent sessions, each covering one functional group:

1. **Map & Pickup Point Selection** (4 checks) — Foundation. If the map doesn't work, nothing else matters.
2. **Dish List Screen** (9 checks) — Core UI. 1 bug found: 'Next' button enabled with empty order.
3. **Order Confirmation Screen** (5 checks) — Business logic. 2 bugs: missing delivery time AND incorrect total.
4. **Order Tracking & Completion** (8 checks) — Timer-driven transitions. All passed.
5. **Edge Cases, Permissions & Performance** (8 checks) — Mobile-specific. 1 critical bug: crash on permission denial.

Each session was completable in one sitting. No dependencies between groups.

### The Results

| Metric | Value |
|---|---|
| Functional checks | 34 |
| ✅ Passed | 30 |
| ❌ Failed | 4 |
| **Pass rate** | **88%** |

**The 4 bugs that matter:**

| ID | Title | Severity | What It Means |
|---|---|---|---|
| **UL-1** | 'Next' button not disabled with empty order | Major | User can proceed to payment with nothing in cart |
| **UL-2** | Estimated delivery time not displayed | Major | User doesn't know when food arrives |
| **UL-3** | Total amount missing delivery fee | Major | User sees incorrect price — trust issue |
| **UL-4** | **App crashes when geolocation is denied** | **Critical** | App is unusable if user denies permission |

UL-4 is the critical finding. A production app that crashes on a standard permission denial is a release blocker. Caught during testing, not by users.

All bugs documented in `evidence/bug-reports/` with device environment, steps to reproduce, expected vs. actual.

<a id="-español"></a>
<img src=".github/readme/s03.svg" width="100%" alt="Español"/>


### El Problema

**Urban Lunch** era una app Android para pedir comida. Se veía bien en la superficie — mapa, lista de platillos, seguimiento de pedidos. Pero las apps móviles tienen modos de fallo que las web no tienen.

¿Qué pasa cuando el usuario deniega la geolocalización? La mayoría de las apps lo manejan correctamente. Urban Lunch **se caía por completo** — UL-4, severidad Crítica.

¿Qué pasa cuando se calcula el total del pedido? La tarifa de envío no se incluía en la suma — UL-3, Grave. Los usuarios ven un precio y pagan otro.

No son problemas de píxeles UI. Son **fallos específicos de móvil** — permisos, temporizadores, lógica de negocio — que solo aparecen cuando probás en un dispositivo real (o emulador) con un flujo de usuario real.

### Por Qué Importa

Las pruebas móviles no son "pruebas web en una pantalla más chica." Son una disciplina diferente:

| Concepto | Por Qué es Diferente |
|---|---|
| **Permisos** | Denegar geolocalización puede tirar la app si no se maneja (UL-4) |
| **Transiciones por timer** | Pantallas que avanzan solas después de X segundos necesitan validación precisa |
| **Carga del mapa** | En un dispositivo real, el tiempo de carga importa. >3 segundos y los usuarios se van. |
| **Transiciones de pantalla** | Las animaciones deben ser suaves — transiciones entrecortadas se sienten rotas. |
| **Stock/cantidad** | El botón '+' debe deshabilitarse si no hay stock. En móvil es un target táctil, no un clic de mouse. |

4 bugs. 3 de alto impacto. Un crash crítico. Ese es el gap que cubren las pruebas específicas de móvil.

### El Enfoque — Alcance y Recortes

Diseñé y ejecuté **34 verificaciones funcionales** en **5 grupos** con un emulador Android (Android Studio AVD):

| Grupo | Área | Verificaciones | ✅ | ❌ |
|---|---|---|---|---|
| 1 | Mapa y Selección de Punto de Recogida | 4 | 4 | 0 |
| 2 | Pantalla de Lista de Platillos | 9 | 8 | 1 |
| 3 | Pantalla de Confirmación del Pedido | 5 | 3 | 2 |
| 4 | Seguimiento y Finalización del Pedido | 8 | 8 | 0 |
| 5 | Casos Límite, Permisos y Rendimiento | 8 | 7 | 1 |
| **Total** | | **34** | **30** | **4** |

**Tasa de aprobación: 88%** — 4 bugs encontrados, 3 de alto impacto.

**Lo que se recortó:**
- Sin automatización — primer ciclo móvil manual para entender el comportamiento
- Sin iOS — solo Android (la plataforma objetivo)
- Sin matriz de dispositivos — probado en una configuración AVD (documentada)
- Sin pruebas de rendimiento — la validación funcional era la prioridad

> 34 verificaciones, 4 bugs. La tasa de aprobación se ve bien (88%), pero 1 de esos bugs era un crash crítico. Ese es el que importa.

### Stack — Elegido por Necesidad

| Herramienta | Por Qué, No Solo Qué |
|---|---|
| **Android Studio + AVD** | El emulador oficial de Android. Elegido porque es la herramienta estándar — sin emuladores de terceros. |
| **Android Emulator (AVD)** | Simula un dispositivo real sin hardware físico. Configurable: resolución, versión SO, permisos. |
| **Jira** | El equipo lo usaba. 4 bugs con detalles de dispositivo y SO. |
| **Excel / Google Sheets** | Checklist portable. 34 ítems, bilingüe EN/ES. |

Android Studio fue elegido porque la app estaba hecha para Android. Sin framework cross-platform — solo el emulador nativo con el APK real.

### Cómo se Fragmentó

5 sesiones independientes, cada una cubriendo un grupo funcional:

1. **Mapa y Selección de Punto de Recogida** (4 checks) — Fundación. Si el mapa no funciona, nada más importa.
2. **Pantalla de Lista de Platillos** (9 checks) — UI principal. 1 bug: botón 'Siguiente' habilitado con pedido vacío.
3. **Pantalla de Confirmación del Pedido** (5 checks) — Lógica de negocio. 2 bugs: tiempo estimado faltante Y total incorrecto.
4. **Seguimiento y Finalización** (8 checks) — Transiciones por timer. Todos aprobados.
5. **Casos Límite, Permisos y Rendimiento** (8 checks) — Específicos de móvil. 1 bug crítico: crash al denegar permiso.

Cada sesión era completable en una sentada. Sin dependencias entre grupos.

### Los Resultados

| Métrica | Valor |
|---|---|
| Verificaciones funcionales | 34 |
| ✅ Aprobados | 30 |
| ❌ Fallidos | 4 |
| **Tasa de aprobación** | **88%** |

**Los 4 bugs que importan:**

| ID | Título | Severidad | Lo que significa |
|---|---|---|---|
| **UL-1** | Botón 'Siguiente' no se deshabilita con pedido vacío | Grave | Usuario puede seguir sin nada en el carrito |
| **UL-2** | Tiempo estimado de entrega no se muestra | Grave | Usuario no sabe cuándo llega la comida |
| **UL-3** | Total no incluye tarifa de envío | Grave | Usuario ve precio incorrecto — problema de confianza |
| **UL-4** | **La app se cierra al denegar geolocalización** | **Crítico** | App inusable si el usuario deniega el permiso |

UL-4 es el hallazgo crítico. Una app en producción que se cae por una denegación de permiso estándar es un bloqueador de release. Atrapado durante las pruebas, no por los usuarios.

Todos los bugs documentados en `evidence/bug-reports/` con entorno del dispositivo, pasos de reproducción, esperado vs. actual.

<a id="-deliverables--entregables"></a>
<img src=".github/readme/s04.svg" width="100%" alt="Deliverables · Entregables"/>


| File · Archivo | What it contains · Qué contiene |
|---|---|
| [`test-cases/Luis_Manco_Sprint6_Mobile_Testing_v1.xlsx`](test-cases/Luis_Manco_Sprint6_Mobile_Testing_v1.xlsx) | 34 checks with results · 34 comprobaciones con resultados |
| [`evidence/bug-reports/Urban_Lunch_bugs_jira.doc`](evidence/bug-reports/Urban_Lunch_bugs_jira.doc) | Urban Lunch bug reports from Jira · Reportes de bugs de Urban Lunch en Jira |
| [`evidence/bug-reports/Mobile_tests_bugs_jira.doc`](evidence/bug-reports/Mobile_tests_bugs_jira.doc) | Mobile test bug reports from Jira · Reportes de bugs de las pruebas móviles en Jira |

<br>

<div align="center">

<a href="https://github.com/AMluisXVI"><img src="https://img.shields.io/badge/MORE_PROJECTS-000000?style=flat-square&logo=github&logoColor=e6edf3"/></a>
<a href="https://amluisxvi.github.io"><img src="https://img.shields.io/badge/PORTFOLIO-000000?style=flat-square&logo=googlechrome&logoColor=ffb86c"/></a>
<a href="https://www.linkedin.com/in/amluis16/"><img src="https://img.shields.io/badge/LINKEDIN-000000?style=flat-square&logo=linkedin&logoColor=58a6ff"/></a>

<br><br>
<img src=".github/readme/footer.svg" width="100%"/>

</div>
