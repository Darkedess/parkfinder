<p align="center">
  <img src="./ParkFinder_Logo.svg" alt="ParkFinder Logo" width="320" />
</p>

<h1 align="center">ParkFinder</h1>
<p align="center">
  <strong>Plataforma Inteligente de Monitoreo y Reserva de Estacionamientos en Tiempo Real</strong><br />
  Distrito Nacional, Santo Domingo, República Dominicana
</p>
<p align="center">
  <a href="https://darkedess.github.io/parkfinder/ParkFinder_Prototipo.html"><strong>Ver Prototipo Interactivo en Vivo (App Móvil + Portal B2B) →</strong></a>
</p>

---

## Descripción General

**ParkFinder** es un proyecto de diseño de producto digital y gestión estratégica (modelo **B2B2C**) creado para resolver la pérdida de tiempo, la falta de información previa y la congestión vehicular asociadas a la búsqueda de estacionamiento en establecimientos comerciales de Santo Domingo.

La solución conecta una **aplicación móvil para conductores (iOS/Android)** con un **portal web de monitoreo para establecimientos comerciales**, utilizando **cámaras IP con visión artificial (OpenCV/YOLOv8) en nodos Edge** para conteo en tiempo real (`< 5 s`), **pagos digitales integrados** vía pasarela local (Azul/CardNET) y una **zona delimitada con validación por código QR** en garita para garantizar cada espacio reservado.

---

## Entregables del Proyecto (v2.0)

| Archivo | Descripción |
| :--- | :--- |
| **[ParkFinder_Documento_Maestro.docx](./ParkFinder_Documento_Maestro.docx)** | Documento ejecutivo completo con portada, análisis de encuesta real (`n = 62`), Business Model Canvas, finanzas a 24 meses, arquitectura técnica, casos de uso, Gantt, matriz de riesgos y referencias APA 7 (incluye 4 figuras de alta resolución). |
| **[ParkFinder_Documento_Maestro.md](./ParkFinder_Documento_Maestro.md)** | Versión fuente en Markdown con diagramas Mermaid (organigrama, arquitectura Edge–Cloud, flujos UI y cronograma Gantt). |
| **[ParkFinder_Modelo_Financiero.xlsx](./ParkFinder_Modelo_Financiero.xlsx)** | Modelo financiero dinámico en Excel con 4 hojas vinculadas por fórmulas (`1_Supuestos_y_CAPEX`, `2_Proyeccion_24_Meses`, `3_Resumen_Ejecutivo`, `4_Precision_Vision_AI`). |
| **[ParkFinder_Prototipo.html](./ParkFinder_Prototipo.html)** | Prototipo interactivo navegable (abrir con doble clic en cualquier navegador). Sincroniza en tiempo real la **App Móvil de Conductores** (mapa del Polígono Central, pago RD\$, código QR) con el **Portal Web B2B** (dashboard en vivo y validador QR en garita). |
| **[ParkFinder_Logo.svg](./ParkFinder_Logo.svg)** | Logotipo vectorial oficial de ParkFinder en formato SVG. |
| **`archivo_original/`** | Respaldo histórico de los borradores académicos, pantallas iniciales y documentación de la versión 1.0. |

---

## Cifras Clave Validadas

- **Validación de campo (`n = 62` conductores en Santo Domingo):**
  - **59.7%** ha dejado de visitar un comercio por falta de estacionamiento.
  - **80.6%** pierde al menos 5 minutos buscando parqueo (**22.6%** pierde más de 15 minutos).
  - **79.0%** señala la disponibilidad en tiempo real como la funcionalidad más valiosa.
  - **91.9%** estaría dispuesto (41.9% sí; 50.0% según el establecimiento) a pagar RD\$100–200 por una reserva garantizada.
- **Viabilidad financiera (proyección conservadora a 24 meses):**
  - **Inversión inicial (CAPEX):** `RD$1,250,000` (MVP + hardware para 3 comercios piloto + instalación + legal + marketing + contingencia).
  - **Ingresos proyectados:** `RD$1,440,000` (Año 1 progresivo) → `RD$4,650,000` (Año 2, promedio 20 comercios).
  - **Punto de equilibrio operativo:** **Mes 13** · **Recuperación del CAPEX:** Meses 20–24.

---

## Cómo Probar el Prototipo Interactivo

1. Abre el **[Prototipo Interactivo en Vivo](https://darkedess.github.io/parkfinder/ParkFinder_Prototipo.html)** directamente desde el navegador (o descarga **[ParkFinder_Prototipo.html](./ParkFinder_Prototipo.html)** para abrirlo offline).
2. En la vista **App Móvil (Conductores)**, selecciona un comercio del Polígono Central, elige horario, completa el pago en RD\$ y obtén tu **Código QR**.
3. Cambia arriba a **Portal Web (Establecimientos)** para ver tu reserva aparecer en vivo, ejecutar el **Check-in QR** en garita y simular eventos de entrada/salida de las cámaras Edge.

---

## Autores

- **Jhon Keiter Carrasco**
- **Vicente Vegazo**
