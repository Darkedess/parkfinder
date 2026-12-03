# PARKFINDER
## Plataforma Inteligente de Monitoreo y Reserva de Estacionamientos en Tiempo Real

**Documento Maestro de Formulación, Arquitectura y Plan de Negocio**  
**Versión:** 2.0 (Edición Profesional)  
**Autores:** Jhon Keiter Carrasco · Vicente Vegazo  
**Ubicación:** Distrito Nacional, Santo Domingo, República Dominicana  
**Año:** 2025–2026  

---

## Resumen Ejecutivo

**ParkFinder** es una plataforma tecnológica B2B2C diseñada para resolver uno de los principales problemas de movilidad urbana en el Distrito Nacional (Santo Domingo): la pérdida de tiempo, congestión y frustración al buscar estacionamiento en establecimientos comerciales. La solución integra una **aplicación móvil para conductores (iOS/Android)** y un **portal web de monitoreo y gestión para establecimientos comerciales**, respaldados por un sistema de **cámaras con visión artificial (OpenCV/YOLO)** en accesos y una **zona delimitada con validación mediante código QR** para garantizar las reservas.

Una encuesta de campo aplicada a **62 conductores en Santo Domingo** validó el problema y la demanda: el **59.7%** ha dejado de visitar un establecimiento por dificultades de estacionamiento, el **80.6%** pierde al menos 5 minutos buscando espacio (y un **22.6%** pierde más de 15 minutos), el **72.6%** usaría una app de disponibilidad en tiempo real y el **91.9%** estaría dispuesto (41.9% sí; 50.0% según el establecimiento) a pagar una tarifa única de RD$100–200 por una reserva garantizada.

El modelo de negocio combina **licencias SaaS mensuales para establecimientos** (Planes Básico y Pro), **comisiones del 10% sobre reservas pagas integradas**, **espacios publicitarios destacados** y una **membresía Premium para usuarios frecuentes**. Con una inversión inicial (**CAPEX**) de **RD$1,250,000** y una estrategia de despliegue progresivo que inicia con un **piloto de 3 establecimientos medianos (100–200 espacios)** en el Distrito Nacional, el proyecto proyecta alcanzar el **punto de equilibrio operativo en el Mes 13** y recuperar la inversión total en el **Mes 20**, generando ingresos estimados de **RD$4,650,000** en el Año 2.

---

## 1. Planteamiento del Problema y Justificación

### 1.1 Planteamiento del Problema
En las zonas de mayor densidad comercial del Distrito Nacional (como Naco, Piantini, Bella Vista, Gazcue y Evaristo Morales), el crecimiento sostenido del parque vehicular —estimado en torno al 5% anual según registros de la Dirección General de Impuestos Internos (DGII)— contrasta con una oferta limitada y poco tecnificada de estacionamientos. Esta brecha genera cuatro impactos directos:

1. **Pérdida de tiempo y estrés para los conductores:** El **75.8%** de los conductores encuestados identifica el tiempo perdido buscando parqueo como su principal dificultad, y el **45.2%** reporta niveles altos o muy altos de estrés (4 y 5 en escala de 1 a 5).
2. **Pérdida de clientes para los comercios:** El **59.7%** de los usuarios encuestados afirma haber dejado de visitar su establecimiento favorito por dificultades de estacionamiento, lo que se traduce en pérdida directa de ventas y menor fidelización.
3. **Ausencia de información en tiempo real:** El **53.2%** señala la falta de información previa sobre disponibilidad como un obstáculo crítico; no existe una plataforma unificada en República Dominicana que muestre ocupación en vivo y permita reservar con pago integrado.
4. **Congestión vehicular e impacto ambiental:** Los vehículos que circulan dando vueltas en búsqueda de espacio agravan el tráfico en vías aledañas e incrementan las emisiones innecesarias de CO₂ y el consumo de combustible.

### 1.2 Justificación
ParkFinder ataca simultáneamente la fricción del conductor y la ineficiencia operativa del comercio mediante tecnología probada y escalable:

- **Valor para el conductor:** Consulta en tiempo real de espacios disponibles, reserva garantizada con pago digital integrado, acceso rápido por QR e integración con Google Maps y Waze.
- **Valor para el establecimiento:** Conteo automatizado de ocupación mediante visión artificial (mucho más económico que cablear sensores individuales por cada plaza), monetización de espacios de alta demanda, analítica histórica de horarios pico y reducción de quejas de clientes.
- **Impacto urbano y sostenible:** Menos vehículos circulando sin destino en horas pico (12:00 PM – 6:00 PM), menor congestión perimetral y reducción de huella de carbono.

---

## 2. Objetivos, Alcance y Hoja de Ruta

### 2.1 Objetivo General
Diseñar e implementar una plataforma tecnológica integral (aplicación móvil para conductores y portal web para establecimientos) que permita visualizar la disponibilidad de estacionamientos en tiempo real y gestionar reservas con pago integrado en el Distrito Nacional, utilizando visión artificial en accesos y validación por código QR.

### 2.2 Objetivos Específicos
1. Desarrollar una aplicación móvil intuitiva (iOS/Android) que muestre disponibilidad en tiempo real con latencia menor a 5 segundos y permita completar una reserva paga en menos de 3 pasos.
2. Implementar un módulo de conteo automatizado basado en **cámaras IP con visión artificial (OpenCV/YOLO)** en entradas y salidas, con precisión superior al 95% en condiciones normales.
3. Establecer un protocolo operativo físico de **zona delimitada con validación por código QR** que garantice la disponibilidad efectiva de los espacios reservados.
4. Desarrollar un portal web de monitoreo y analítica para comercios que permita gestionar reservas, visualizar ocupación histórica y ajustar tarifas.
5. Validar técnica y comercialmente la plataforma mediante un **piloto de 6 meses** en **3 establecimientos medianos (100–200 espacios)** del Distrito Nacional.

### 2.3 Alcance por Fases

| Dimensión | Fase 1: Piloto y Validación (Meses 1–6) | Fase 2: Expansión Comercial (Meses 7–24) |
| :--- | :--- | :--- |
| **Cobertura geográfica** | Polígono Central del Distrito Nacional (Naco, Piantini, Bella Vista). | Todo el Distrito Nacional y expansión gradual a Santo Domingo Este y Santiago. |
| **Tipo de establecimientos** | 3 comercios piloto de capacidad mediana (**100–200 espacios**): clínicas privadas, supermercados y plazas medianas. | Hasta 25 establecimientos, incorporando grandes centros comerciales (>500 espacios como Ágora Mall o Sambil) en el Año 2. |
| **Tecnología de conteo** | Cámaras IP con visión artificial (OpenCV/YOLO) en accesos + zona delimitada (15–20 plazas) validada por QR en garita. | Escalamiento multicámara por niveles/sótanos e integración opcional con barreras automatizadas. |
| **Pagos y reservas** | **Incluidos en Fase 1:** pago digital integrado mediante pasarela local (Azul / CardNET) con tokenización PCI-DSS y comisión del 10%. | Tarifas dinámicas por demanda, suscripciones corporativas y billetera de créditos. |

### 2.4 Exclusiones Explícitas (Fase 1)
Para mantener el enfoque y la viabilidad del proyecto, la Fase 1 **no** contempla:
- Gestión de estacionamientos en la vía pública (parquímetros o calles municipales).
- Espacios exclusivos para motocicletas, bicicletas o áreas de carga/descarga de proveedores.
- Instalación de sensores individuales en cada plaza de parqueo (sustituido por visión artificial en accesos por eficiencia de costos).
- Cobertura fuera del Distrito Nacional durante los primeros 12 meses.

---

## 3. Análisis de Mercado y Validación Empírica

### 3.1 Resultados de la Encuesta de Campo (`n = 62`)
Se aplicó un cuestionario digital estructurado a **62 conductores residentes y visitantes del Distrito Nacional**. A continuación se resumen los hallazgos reales y las decisiones de producto derivadas de cada dato:

| Indicador Evaluado | Resultado Real (`n = 62`) | Implicación para el Diseño de ParkFinder |
| :--- | :--- | :--- |
| **Frecuencia de uso de parqueos** | 56.4% semanal o diario (41.9% semanal, 14.5% diario); 40.3% ocasional. | Base de usuarios con necesidad recurrente apta para modelo freemium + suscripción. |
| **Abandono de comercios por falta de parqueo** | **59.7% Sí** (22.6% varias veces; 37.1% ocasionalmente). | Argumento central de venta B2B: ParkFinder evita pérdida directa de ventas al comercio. |
| **Principales dificultades** | Tiempo perdido (**75.8%**), falta de información (**53.2%**), falta de espacios (**46.8%**), desorganización (21.0%). | Priorizar contador de espacios libres en tiempo real desde la primera pantalla del mapa. |
| **Establecimientos más difíciles** | Centros comerciales (**58.1%**), hospitales/clínicas privadas (**48.4%**), supermercados (**37.1%**), zonas de bares/restaurantes (**37.1%**), universidades (33.9%). | Valida iniciar el piloto en **clínicas, supermercados y plazas de restaurantes** (100–200 espacios) y escalar a grandes malls en Fase 2. |
| **Factores más valorados** | Seguridad/cámaras (**69.4%**), proximidad al destino (**61.3%**), facilidad entrar/salir (**37.1%**), precio económico (9.7%). | Mostrar insignias de *"Vigilancia 24/7 / Cámaras"* y distancia a pie en cada ficha de parqueo. |
| **Horario de mayor conflicto** | Tarde 12:00 PM – 6:00 PM (**58.1%**); Noche 6:00 PM – 10:00 PM (**30.6%**). | Enfocar promociones, personal de soporte y futuras tarifas dinámicas en franja vespertina. |
| **Tiempo promedio perdido** | 5–15 min (**58.1%**), 15–30 min (**21.0%**), >30 min (1.6%). El **80.6%** pierde ≥5 min. | Cuantifica el ahorro de tiempo en la propuesta de valor y campañas de marketing. |
| **Adopción de app en tiempo real** | **72.6% Sí** + 9.7% Tal vez (**82.3%** de aceptación potencial). **82.2%** alta probabilidad de descarga gratuita (4–5/5). | Confirma tracción para la estrategia de adquisición masiva gratuita (B2C). |
| **Funcionalidades más valoradas** | Disponibilidad en vivo (**79.0%**), reserva (**32.3%**), alertas de cupos cercanos (**29.0%**), integración Google Maps/Waze (**27.4%**). | Define el backlog prioritario del MVP (mapa en vivo + reserva + deep-link a Waze/Maps). |
| **Disposición a pagar por reserva (RD$100–200)** | **41.9% Sí** + **50.0% Depende del establecimiento** (**91.9%** favorable o condicional). Solo 8.1% dijo No. | Valida monetización por comisión de reservas pagas en establecimientos de alta demanda. |
| **Disposición a pagar plan Premium** | **72.6% Sí** (reservas prioritarias o descuentos). | Respalda la suscripción mensual de usuarios frecuentes (RD$250/mes). |

### 3.2 Tamaño del Mercado y Segmentación
- **Mercado Total Direccionable (TAM):** ~500,000 conductores activos en el Distrito Nacional y >150 establecimientos comerciales con estacionamiento propio.
- **Mercado Disponible Atendible (SAM — Fase 1 y 2):** ~50 establecimientos medianos (100–200 espacios: clínicas, supermercados, torres médicas y plazas del Polígono Central) + ~150,000 conductores frecuentes de la zona.
- **Mercado Objetivo Inicial (SOM — 24 meses):** 3 comercios en Piloto (Meses 1–6), escalando a 12 comercios al cierre del Año 1 y 25 comercios al cierre del Año 2.

### 3.3 Análisis Competitivo, FODA y 5 Fuerzas de Porter

**Competencia:**
- *Directa:* Aplicaciones locales de directorio o cobro de parqueos (ej. EstacionaRD) que no combinan conteo automatizado por visión artificial con reserva garantizada en tiempo real.
- *Indirecta:* Servicios tradicionales de *valet parking*, boletos físicos en garita y aplicaciones de navegación (Google Maps/Waze) que no reportan ocupación interna de estacionamientos privados.
- *Potencial (internacional):* Plataformas consolidadas como SpotHero o ParkWhiz si decidieran expandirse al Caribe.

**Análisis FODA:**

| Fortalezas | Debilidades |
| :--- | :--- |
| - Conteo por visión artificial: menor costo de hardware y mantenimiento que sensores por plaza.<br>- Modelo B2B2C con pagos integrados y validación física mediante QR.<br>- Validación empírica directa en el mercado de Santo Domingo. | - Dependencia de acuerdos comerciales con administradores de establecimientos.<br>- Curva de aprendizaje y necesidad de calibración ante condiciones de baja luz o lluvia intensa.<br>- Requiere masa crítica de comercios afiliados para retener conductores. |
| **Oportunidades** | **Amenazas** |
| - Crecimiento sostenido del parque vehicular en RD (~5% anual).<br>- Expansión a grandes centros comerciales (Ágora Mall, Sambil, Galería 360) en Fase 2.<br>- Alianzas con clínicas, aseguradoras, apps de movilidad (Uber/inDrive) y alcaldías. | - Resistencia al cambio de administradores de parqueos tradicionales.<br>- Entrada de competidores internacionales con mayor capital.<br>- Fallas de conectividad eléctrica o de internet en establecimientos sin respaldo UPS. |

**Cinco Fuerzas de Porter:**
1. *Amenaza de nuevos entrantes (Moderada):* Crear una app es accesible, pero integrar visión artificial calibrada y cerrar contratos físicos con comercios crea una barrera operativa importante.
2. *Poder de negociación de proveedores (Bajo–Moderado):* Cámaras IP, nodos Edge (Raspberry Pi/Jetson) y servicios cloud (AWS/GCP) son commodities con múltiples proveedores.
3. *Poder de negociación de clientes (Bajo en B2C / Alto en B2B):* Los establecimientos comerciales pueden exigir periodos de prueba gratuitos o comisiones competitivas antes de comprometerse.
4. *Amenaza de sustitutos (Moderada):* Valet parking tradicional y parqueos sin reserva siguen siendo habituales, aunque no eliminan la incertidumbre previa al traslado.
5. *Rivalidad actual (Baja en RD):* Mercado local aún incipiente en soluciones integrales de disponibilidad en vivo + reserva paga garantizada.

---

## 4. Modelo de Negocio, Organización y Plan de Marketing

### 4.1 Business Model Canvas (Alineado con Finanzas)

| Bloque | Definición Estratégica |
| :--- | :--- |
| **Segmentos de Clientes** | 1) Conductores urbanos en Santo Domingo (22–60 años con smartphone).<br>2) Establecimientos comerciales medianos (100–200 espacios: clínicas, supermercados, plazas). |
| **Propuesta de Valor** | *Conductores:* Ahorro de tiempo, certeza de disponibilidad en vivo, seguridad y reserva garantizada con QR.<br>*Comercios:* Menor fuga de clientes, monetización de espacios, analítica de ocupación y control automatizado. |
| **Canales** | App Store / Google Play, redes sociales (Instagram/TikTok/Waze Ads), señalética física en comercios afiliados y venta consultiva B2B directa. |
| **Relación con Clientes** | *B2C:* Autoservicio en app, notificaciones en tiempo real y soporte por chat/WhatsApp.<br>*B2B:* Onboarding asistido, calibración inicial, reportes mensuales y soporte técnico con SLA. |
| **Fuentes de Ingreso** | 1) Licencias SaaS mensuales B2B (Básico RD$6,000/mes; Pro RD$12,000/mes).<br>2) Comisión del 10% sobre cada reserva paga.<br>3) Publicidad destacada en la app (RD$8,000/mes por comercio).<br>4) Membresía Premium B2C (RD$250/mes). |
| **Recursos Clave** | Plataforma de software (App + Portal Web + API), modelos de visión artificial, hardware Edge/cámaras, equipo técnico y comercial, base de datos histórica. |
| **Actividades Clave** | Desarrollo y mantenimiento de software, instalación y calibración de cámaras, gestión de pagos y conciliación, captación comercial B2B y marketing B2C. |
| **Socios Clave** | Pasarelas de pago locales (Azul / CardNET), proveedores de cámaras IP/Edge, administradores de plazas/clínicas y proveedores cloud. |
| **Estructura de Costos** | Desarrollo y mantenimiento de software, hardware e instalación de pilotos, infraestructura cloud, comisiones bancarias, nómina operativa y marketing. |

### 4.2 Identidad Corporativa y Estructura Organizacional
- **Misión:** Transformar la experiencia de estacionamiento urbano en República Dominicana mediante tecnología de visión artificial y reservas digitales que ahorren tiempo a los conductores y optimicen los ingresos de los comercios.
- **Visión:** Consolidarnos en 3 años como la plataforma líder de movilidad y gestión inteligente de estacionamientos en el Caribe, impulsando ciudades más ordenadas y sostenibles.
- **Valores:** Innovación práctica, Transparencia en tiempo real, Seguridad y privacidad, Eficiencia operativa y Sostenibilidad urbana.

**Organigrama Funcional (Etapa Temprana — Equipo Lean):**

```mermaid
flowchart TD
    DG["Dirección General / Product Lead"]
    DG --> TEC["Líder de Tecnología y Visión Artificial"]
    DG --> OPS["Operaciones e Instalaciones"]
    DG --> COM["Comercial y Marketing"]
    TEC --> DEV["Desarrolladores Full-Stack / Móvil"]
    TEC --> CV["Especialista CV / Edge"]
    OPS --> INST["Técnicos de Instalación y Calibración"]
    OPS --> SUP["Soporte a Usuarios y Comercios"]
    COM --> B2B["Ejecutivo de Alianzas B2B"]
    COM --> MKT["Marketing Digital"]
```

### 4.3 Planes de Servicio y Estrategia de Marketing

| Plan | Público | Precio | Funcionalidades Incluidas |
| :--- | :--- | :--- | :--- |
| **Usuario Gratuito** | Conductores | **RD$0 / mes** | Consulta de disponibilidad en tiempo real, navegación con Google Maps/Waze, historial básico y acceso a reservas pagas estándar (con anuncios no intrusivos). |
| **Usuario Premium** | Conductores frecuentes | **RD$250 / mes** | Experiencia sin anuncios, prioridad de reserva en horas pico (12:00 PM – 6:00 PM), cancelación flexible hasta 10 min antes, alertas automáticas de cupo libre y 5% de descuento en reservas. |
| **Comercio Básico** | Establecimientos (100–150 espacios) | **RD$6,000 / mes** | Conteo en tiempo real (hasta 2 accesos con cámara), dashboard web de ocupación, gestión de reservas con QR y soporte técnico estándar. |
| **Comercio Pro** | Establecimientos (150–200+ espacios) | **RD$12,000 / mes** | Todo lo del Plan Básico + hasta 4 accesos/niveles, analítica histórica avanzada, exportación de reportes, configuración de tarifas por franja horaria y soporte prioritario. |
| **Destacado en App** | Add-on B2B opcional | **RD$8,000 / mes** | Posicionamiento preferencial en búsquedas cercanas y etiqueta de *"Recomendado"* en el mapa. |

---

## 5. Plan Financiero Realista (CAPEX, OPEX y Proyección 24 Meses)

> **Nota metodológica:** Todas las cifras están expresadas en **Pesos Dominicanos (RD$)** bajo supuestos conservadores de adopción progresiva (piloto en 3 establecimientos durante los primeros 6 meses, creciendo a 12 al final del Año 1 y 25 al final del Año 2).

### 5.1 Inversión Inicial (CAPEX)

| Concepto | Detalle | Costo Estimado (RD$) |
| :--- | :--- | ---: |
| **Desarrollo MVP (App + Portal + Backend)** | App móvil (iOS/Android), portal web B2B, API, integración pasarela local y pipeline OpenCV/YOLO. | 550,000 |
| **Hardware para Piloto (3 comercios)** | 6 cámaras IP exteriores con IR nocturno + 3 nodos Edge (Jetson/Raspberry Pi) + 3 lectores QR + UPS básicos + señalética de zona reservada. | 240,000 |
| **Instalación, Cableado y Calibración** | Mano de obra técnica, pruebas de campo y calibración inicial en los 3 comercios piloto. | 120,000 |
| **Constitución Legal y Pasarela de Pagos** | Registro mercantil, contratos B2B, términos de privacidad (Ley 172-13) y certificación con Azul/CardNET. | 90,000 |
| **Marketing de Lanzamiento (Fase Beta)** | Campañas segmentadas en Distrito Nacional, material POP en comercios piloto e incentivos de primera reserva. | 150,000 |
| **Fondo de Contingencia (≈8.7%)** | Reserva para imprevistos técnicos o ajustes de instalación. | 100,000 |
| **TOTAL INVERSIÓN INICIAL (CAPEX)** | | **1,250,000** |

### 5.2 Costos Operativos Mensuales (OPEX)

| Partida Operativa | Etapa Piloto — Año 1 (RD$/mes) | Etapa Expansión — Año 2 (RD$/mes) |
| :--- | ---: | ---: |
| **Nómina Lean / Honorarios Equipo Base** | 120,000 | 195,000 |
| **Infraestructura Cloud (AWS/GCP, DB, Mapas API)** | 18,000 | 32,000 |
| **Mantenimiento, Calibración y Soporte en Campo** | 15,000 | 25,000 |
| **Marketing Digital Continuo** | 22,000 | 30,000 |
| **Gastos Administrativos, Contabilidad y Seguros** | 10,000 | 18,000 |
| **TOTAL OPEX MENSUAL** | **185,000** | **300,000** |

### 5.3 Proyección de Ingresos y Rentabilidad (24 Meses)

**Supuestos clave de ingresos:**
- *Ticket promedio de reserva:* **RD$150** → Comisión ParkFinder (10%): **RD$15 por reserva** (neto de pasarela se asume margen operativo de comisión ~RD$11.50 tras ~2.3% de procesamiento bancario; para claridad financiera se refleja el ingreso bruto y el costo de pasarela en gastos variables).
- *Curva de adopción:* Meses 1–3 en desarrollo (0 ingresos); Meses 4–6 piloto activo en 3 comercios (licencia promocional 50% + primeras reservas); Meses 7–12 escalamiento gradual hasta 12 comercios; Año 2 consolidación promedio de 20 comercios (cerrando en 25 comercios).

| Fuente de Ingreso | Año 1 (Meses 1–12, progresivo) | Año 2 (Promedio 20 comercios) |
| :--- | ---: | ---: |
| **Licencias B2B (60% Básico RD$6k / 40% Pro RD$12k)** | RD$612,000 | RD$2,016,000 |
| **Comisiones por Reservas (10% sobre RD$150 promedio)** | RD$360,000 *(2,000 res./mes prom. H2)* | RD$900,000 *(5,000 res./mes prom.)* |
| **Publicidad Destacada en App (RD$8,000/mes)** | RD$288,000 *(3–5 comercios H2)* | RD$768,000 *(8 comercios prom.)* |
| **Suscripciones Usuario Premium (RD$250/mes)** | RD$180,000 *(60–120 usuarios H2)* | RD$966,000 *(322 usuarios prom.)* |
| **TOTAL INGRESOS BRUTOS** | **RD$1,440,000** | **RD$4,650,000** |
| **OPEX Anual + Costo Pasarela (~2.5% reservas)** | RD$2,229,000 | RD$3,622,500 |
| **EBITDA / Resultado Operativo Anual** | **-RD$789,000** *(etapa de inversión)* | **+RD$1,027,500** |

**Indicadores Financieros Clave:**
- **Punto de Equilibrio Operativo (Break-even mensual):** **Mes 13** (al alcanzar ~14 comercios activos + ~2,800 reservas/mes + 200 usuarios Premium, generando ~RD$305,000/mes frente a un OPEX de RD$300,000/mes).
- **Recuperación del CAPEX (Payback):** Estimada entre los **Meses 20 y 24** considerando reinversión parcial en hardware para nuevos comercios (el hardware de nuevos comercios a partir del Mes 7 se financia mediante una cuota única de instalación o contrato anual de permanencia).

---

## 6. Arquitectura Técnica y Protocolo Operativo Físico

### 6.1 Arquitectura de Extremo a Extremo
Para cumplir el requerimiento de actualización en **menos de 5 segundos** y mantener bajos costos de ancho de banda, el procesamiento de video se realiza en el borde (*Edge Computing*) dentro de cada establecimiento, enviando a la nube únicamente eventos ligeros de conteo (JSON), nunca video crudo continuo.

```mermaid
flowchart LR
    subgraph EST["Establecimiento Comercial (Edge)"]
        CAM["Cámaras IP Entrada/Salida (IR Nocturno)"] --> EDGE["Nodo Edge (Jetson Nano / RPi 5)<br/>OpenCV + YOLOv8"]
        QR["Lector QR / Tablet Garita"] --> EDGE
    end

    subgraph CLOUD["Infraestructura Cloud (AWS / GCP)"]
        EDGE -- "HTTPS / MQTT (eventos JSON)" --> API["API Gateway + Backend (Node.js / FastAPI)"]
        API <--> REDIS["Redis (Estado en vivo < 5s)"]
        API <--> DB["PostgreSQL (Usuarios, Reservas, Históricos)"]
        API <--> PAY["Pasarela de Pagos Local (Azul / CardNET)"]
        API -- "WebSockets / Push" --> WS["Servicio de Tiempo Real"]
    end

    subgraph CLIENTS["Aplicaciones Cliente"]
        WS --> APP["App Móvil Conductores (Flutter / React Native)"]
        WS --> WEB["Portal Web Comercios (React / Next.js)"]
    end
```

### 6.2 Protocolo de Control Físico de Reservas (Cómo se Garantiza el Espacio)
Uno de los mayores riesgos operativos de cualquier app de parqueo es que un conductor sin reserva ocupe el espacio reservado por otro usuario. ParkFinder resuelve esto sin requerir barreras costosas en cada plaza:

1. **Zona Delimitada ParkFinder:** Cada comercio asigna un bloque físico señalizado de **15 a 20 espacios** (preferiblemente cerca del acceso principal) exclusivos para reservas por app.
2. **Validación por QR en Garita / Barrera:** Al llegar, el conductor muestra el **código QR dinámico** de su reserva (o se verifica su matrícula). El agente de garita (o lector automático integrado a la barrera) escanea el QR en la tablet del portal web, confirmando la entrada y habilitando el acceso a la Zona ParkFinder.
3. **Ventana de Tolerancia y Liberación Automática:** Si el usuario no realiza *check-in* dentro de los **15 minutos** posteriores a su hora de llegada programada, el sistema envía una alerta; tras 20 minutos sin respuesta, la reserva expira y el cupo se libera automáticamente para otro usuario.
4. **Conciliación de Conteo:** El conteo neto de la cámara de entrada/salida se cruza con las reservas activas para mostrar al público dos cifras claras: *Espacios Generales Libres* y *Cupos Reservables Disponibles*.

### 6.3 Desempeño Esperado de Visión Artificial por Condición Ambiental

| Condición Ambiental | Falso Positivo | Falso Negativo | Precisión Estimada | Mitigación Técnica |
| :--- | :---: | :---: | :---: | :--- |
| Condiciones normales (día) | 1.0% | 1.0% | **98.0%** | Modelo YOLOv8 ajustado al ángulo de garita. |
| Noche (con iluminación / IR) | 2.0% | 3.0% | **95.0%** | Cámaras IP con visión nocturna infrarroja y foco LED en acceso. |
| Lluvia moderada | 2.0% | 3.0% | **95.0%** | Carcasa IP67 con visera protectora antilluvia. |
| Lluvia intensa | 4.0% | 5.0% | **91.0%** | Filtrado temporal multi-frame + ajuste manual rápido en garita. |
| Lente sucio / obstruido | 8.0% | 5.0% | **87.0%** | Alerta automática de baja confianza + limpieza quincenal preventiva. |

---

## 7. Requerimientos y Casos de Uso

### 7.1 Requerimientos Funcionales (RF)
- **Conductores (App Móvil):**
  - `RF-01`: Registro, inicio de sesión, recuperación de contraseña y gestión de perfil/vehículo (placa).
  - `RF-02`: Mapa interactivo del Distrito Nacional con pines que muestran **cantidad exacta de espacios libres en tiempo real** y tarifa en RD$.
  - `RF-03`: Filtros por proximidad, disponibilidad, seguridad (cámaras/vigilancia) y precio; apertura de ruta directa en Google Maps o Waze.
  - `RF-04`: Reserva de espacio con selección de fecha/hora, **pago digital integrado** (tarjeta de crédito/débito vía pasarela local) y emisión de código QR único.
  - `RF-05`: Cancelación de reserva con política de reembolso y notificaciones push (confirmación, recordatorio 15 min antes, expiración).
- **Establecimientos (Portal Web / Tablet Garita):**
  - `RF-06`: Dashboard en tiempo real con ocupación general, cupos reservados activos y estado de cámaras Edge.
  - `RF-07`: Escáner de código QR para validar entrada/salida (*check-in / check-out*) y registro de incidencias.
  - `RF-08`: Gestión de capacidad, bloqueo temporal de espacios por mantenimiento y configuración de tarifas.
  - `RF-09`: Reportes históricos exportables (PDF/CSV) de ocupación por hora, día, ingresos y tasa de no-show.
- **Sistema Central:**
  - `RF-10`: Sincronización en tiempo real entre nodos Edge, base de datos, app móvil y portal web.
  - `RF-11`: Conciliación financiera automatizada de reservas y cálculo de comisiones para liquidación mensual a comercios.

### 7.2 Requerimientos No Funcionales (RNF)
- **Rendimiento:** Actualización de disponibilidad `< 5 segundos` (p95); soporte inicial para `1,000 usuarios concurrentes` en piloto.
- **Seguridad y Privacidad:** Cifrado en tránsito (TLS 1.3) y en reposo (AES-256); cumplimiento **PCI-DSS** mediante tokenización (ParkFinder nunca almacena números completos de tarjeta ni CVC); autenticación de dos factores (2FA) para administradores de comercios; cumplimiento de la **Ley 172-13** de Protección de Datos Personales de República Dominicana.
- **Usabilidad:** Flujo de reserva en máximo 3 pasos desde la selección del comercio; interfaz 100% en español (con soporte inglés opcional).
- **Disponibilidad:** SLA objetivo de `99.5%` en la nube y operación tolerante a desconexiones breves en el nodo Edge (caché local + respaldo UPS).

### 7.3 Especificación de Casos de Uso Principales

| ID | Nombre | Actores | Flujo Principal Resumido | Flujos Alternativos / Excepciones |
| :--- | :--- | :--- | :--- | :--- |
| **CU-01** | Consultar disponibilidad y reservar con pago | Conductor, Sistema, Pasarela de Pagos | 1. Selecciona comercio en el mapa con cupos libres.<br>2. Elige fecha, hora de llegada y duración.<br>3. Sistema bloquea temporalmente el cupo (5 min) y procesa pago vía Azul/CardNET.<br>4. Sistema confirma reserva, descuenta cupo reservable y genera **código QR**. | **FA-01:** Sin cupos → sugiere comercios cercanos disponibles.<br>**FE-01:** Pago rechazado → libera el cupo y permite cambiar tarjeta. |
| **CU-02** | Validar ingreso/salida con QR | Conductor, Agente de Garita, Sistema | 1. Conductor llega al acceso y presenta QR.<br>2. Agente escanea QR desde portal/tablet.<br>3. Sistema valida vigencia y cambia estado a *"En curso"*.<br>4. Al salir, se registra *check-out* y se libera el cupo. | **FA-01:** QR ilegible → validación por número de reserva o placa.<br>**FE-01:** Reserva expirada (>20 min tarde) → sistema indica reubicar a parqueo general sujeto a cupo. |
| **CU-03** | Cancelar reserva | Conductor, Sistema, Pasarela de Pagos | 1. Conductor accede a *"Mis reservaciones"* y pulsa cancelar.<br>2. Si faltan >15 min para el inicio, sistema cancela sin penalidad, inicia reembolso/reverso y libera el espacio. | **FA-01:** Cancelación con <15 min → aplica cargo administrativo configurado o crédito parcial según política. |
| **CU-04** | Monitorear ocupación en tiempo real | Administrador de Comercio, Nodo Edge | 1. Cámaras envían conteos JSON cada ≤5 s al backend.<br>2. Dashboard actualiza porcentajes, curva por hora y estado de zona reservada. | **FE-01:** Caída de internet en nodo Edge → dashboard marca alerta *"Modo offline"* y muestra último dato válido con marca de tiempo. |
| **CU-05** | Calibrar cámaras y validar precisión | Técnico / Administrador, Nodo Edge | 1. Administrador activa modo calibración en el portal.<br>2. Sistema ejecuta prueba guiada de conteo (vehículos de entrada/salida) y compara contra conteo manual de verificación.<br>3. Confirma precisión ≥95% y guarda parámetros. | **FA-01:** Precisión <95% → sistema solicita ajuste de ángulo/zona de detección (ROI).<br>**FE-01:** Cámara sin señal → genera ticket de soporte técnico automático. |
| **CU-06** | Generar reportes históricos y conciliación | Administrador de Comercio, Sistema | 1. Selecciona rango de fechas (día/semana/mes).<br>2. Sistema calcula ocupación promedio, horas pico, ingresos por reservas y comisión ParkFinder.<br>3. Permite exportar en PDF o Excel. | **FA-01:** Rango sin datos → muestra aviso informativo y sugiere último período activo. |

---

## 8. Arquitectura de Información y Lineamientos UI/UX

Para corregir las inconsistencias detectadas en los prototipos iniciales, el diseño de interfaz debe separar estrictamente las dos experiencias y garantizar **100% de localización a Santo Domingo (RD$)**:

```mermaid
flowchart LR
    subgraph MOVIL["App Móvil — Conductores"]
        L["Login / Registro"] --> MAP["Mapa Santo Domingo<br/>(Pines con cupos en vivo + RD$)"]
        MAP --> DET["Detalle del Comercio<br/>(Cupos libres, seguridad, horario, Waze)"]
        DET --> HOR["Selección de Horario y Duración"]
        HOR --> PAG["Pago Integrado (RD$)<br/>(Tarjetas tokenizadas)"]
        PAG --> QRV["Confirmación + Código QR<br/>+ Botón Cancelar"]
        MAP --> MIS["Mis Reservaciones"]
        MAP --> PER["Perfil, Vehículo y Plan Premium"]
    end

    subgraph PORTAL["Portal Web / Tablet — Establecimientos"]
        WL["Login 2FA Admin"] --> DASH["Dashboard en Vivo<br/>(Ocupación %, Zona QR, Alertas Edge)"]
        DASH --> SCAN["Validador QR Garita<br/>(Check-in / Check-out)"]
        DASH --> RES["Gestión de Reservas y Tarifas"]
        DASH --> REP["Reportes Históricos y Liquidación"]
    end
```

**Estándares obligatorios para los mockups definitivos:**
1. **Identidad propia:** Logotipo vectorial limpio (SVG) de ParkFinder (sin fotografías generadas con marcas de agua), paleta coherente (Azul Marino `#0F2A4A` primario, Verde `#16A34A` disponible, Ámbar `#F59E0B` ocupación alta, Rojo `#DC2626` lleno).
2. **Localización total:** Mapa real del Polígono Central de Santo Domingo, ejemplos de comercios acordes a 100–200 espacios (ej. *Plaza Naco*, *Centro Médico Piantini*, *Supermercado Bella Vista*), precios siempre en **RD$** y 100% en español.
3. **Dato clave en primer plano:** Cada tarjeta y pin del mapa debe destacar en negrita la disponibilidad en vivo (ej. **`28 espacios libres · RD$150 reserva`**) junto a la insignia de seguridad con cámaras.

---

## 9. Cronograma de Implementación (6 Meses / 24 Semanas)

El cronograma alinea el desarrollo técnico, la instalación física y la evaluación piloto sin compresiones irreales:

```mermaid
gantt
    title Cronograma de Implementación ParkFinder — Fase 1 (24 Semanas)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section 1. Diseño y Arquitectura
    Especificación técnica y UI/UX en Figma   :a1, 2025-05-01, 21d
    Acuerdos legales con 3 comercios piloto   :a2, 2025-05-08, 21d

    section 2. Desarrollo MVP y Visión Artificial
    Backend API, BD y pasarela Azul/CardNET   :b1, 2025-05-22, 42d
    App Móvil (Conductores) y Portal Web B2B  :b2, 2025-05-29, 49d
    Entrenamiento y pruebas OpenCV/YOLO Edge  :b3, 2025-06-05, 35d

    section 3. Despliegue Piloto
    Instalación cámaras, Edge y señalética QR :c1, 2025-07-17, 14d
    Calibración en campo y QA de integración  :c2, 2025-07-31, 14d

    section 4. Operación Piloto y Validación
    Operación piloto en 3 comercios (6 sem.)  :d1, 2025-08-14, 42d
    Encuestas usuarios y entrevistas gerentes :d2, 2025-09-11, 21d

    section 5. Cierre y Lanzamiento
    Ajustes de producto y manuales operativos :e1, 2025-09-25, 21d
    Lanzamiento comercial Distrito Nacional   :milestone, m1, 2025-10-16, 1d
```

---

## 10. Gestión de Riesgos (Matriz Cuantitativa)

Escala unificada: **Probabilidad (P)** de `1` (Muy baja) a `5` (Muy alta); **Impacto (I)** de `1` (Mínimo) a `5` (Crítico); **Nivel de Riesgo = P × I** (`1–6` Bajo, `8–14` Medio, `15–25` Alto/Crítico).

| ID | Categoría | Riesgo Identificado | P (1–5) | I (1–5) | Nivel | Estrategia | Plan de Mitigación / Contingencia |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **R-01** | Técnico | Degradación de precisión en cámaras por lluvia intensa o baja iluminación. | 3 | 4 | **12 (Medio)** | Mitigar | Carcasas IP67 con visera, cámaras IR nocturnas, recalibración mensual y ajuste rápido en garita. |
| **R-02** | Técnico | Fallos de sincronización Edge–Cloud por cortes de internet o energía en el comercio. | 4 | 4 | **16 (Alto)** | Mitigar | Respaldo UPS en nodo Edge, reconexión automática con cola local y alerta inmediata de estado offline. |
| **R-03** | Operativo | Ocupación indebida de espacios reservados por vehículos sin reserva. | 3 | 5 | **15 (Alto)** | Mitigar | Zona delimitada físicamente + validación obligatoria de QR en garita + señalética clara. |
| **R-04** | Comercial | Resistencia de comercios medianos a adoptar la plataforma o pagar licencia. | 3 | 5 | **15 (Alto)** | Mitigar | Piloto con tarifa promocional (50% dto.), demostración en vivo y evidencia de recuperación de ventas (59.7% abandono). |
| **R-05** | Mercado | Baja adopción inicial o retención de conductores en la app. | 3 | 4 | **12 (Medio)** | Mitigar | App gratuita, campañas hiperlocales en Polígono Central, señalética QR en comercios y primera reserva con descuento. |
| **R-06** | Financiero | Sobrecostos en desarrollo o retraso en punto de equilibrio. | 3 | 4 | **12 (Medio)** | Mitigar | Fondo de contingencia incluido en CAPEX, alcance MVP priorizado y control mensual de OPEX. |
| **R-07** | Legal / Seguridad | Incidente de privacidad de datos personales o fraude en pagos. | 2 | 5 | **10 (Medio)** | Transferir / Mitigar | Procesamiento 100% tokenizado con pasarela PCI-DSS (Azul/CardNET), cifrado TLS/AES-256 y cumplimiento Ley 172-13. |
| **R-08** | Proveedores | Retraso en importación o entrega de cámaras IP / nodos Edge. | 3 | 3 | **9 (Medio)** | Mitigar | Compras anticipadas en Semana 4 y homologación de al menos 2 proveedores locales/internacionales. |

---

## 11. Marco Investigativo y Métricas de Éxito (KPIs)

### 11.1 Metodología de Validación
- **Enfoque:** Mixto (cuantitativo y cualitativo), diseño no experimental y longitudinal durante la ventana de operación piloto.
- **Instrumentos:**
  - *Cuantitativos:* Telemetría automática en base de datos (latencia, precisión de conteo, tasa de ocupación, reservas completadas vs. canceladas) y pruebas de carga con JMeter.
  - *Cualitativos:* Cuestionarios de usabilidad basados en el modelo TAM (Technology Acceptance Model) aplicados tras 30 días de uso y entrevistas semiestructuradas a los gerentes de los 3 comercios piloto.
- **Ética y Protección de Datos:** Consentimiento informado digital al registrarse, anonimización de estadísticas agregadas y cumplimiento estricto de la **Ley No. 172-13** sobre Protección de Datos de Carácter Personal en República Dominicana (sin almacenamiento de grabaciones de rostros ni placas fuera de la ventana operativa necesaria).

### 11.2 Indicadores Clave de Desempeño (KPIs del Piloto)
1. **Precisión de conteo:** ≥ 95% de coincidencia entre conteo de visión artificial y auditorías manuales.
2. **Latencia de actualización:** < 5 segundos en el 95% de los eventos de entrada/salida.
3. **Adopción B2C:** ≥ 500 usuarios registrados y ≥ 300 reservas completadas al cierre de las 6 semanas de piloto.
4. **Satisfacción (CSAT / NPS):** Calificación promedio ≥ 4.2/5.0 en usuarios y renovación del 100% de los 3 comercios piloto hacia Fase 2.
5. **Tasa de incidencias en zona reservada:** < 3% de reservas con conflictos físicos de ocupación.

---

## 12. Conclusiones

ParkFinder aborda una problemática urbana comprobada empíricamente en Santo Domingo con una arquitectura técnicamente viable y financieramente realista. Al reemplazar sensores individuales costosos por **cámaras con visión artificial en accesos**, incorporar un **protocolo físico de zona delimitada con validación QR** e integrar **pagos digitales desde la Fase 1**, el proyecto elimina las principales barreras de costo y operación del sector.

La validación con 62 conductores respalda tanto la tracción gratuita (82.2% alta probabilidad de descarga) como la disposición de pago (91.9% favorable o condicional para reservas garantizadas y 72.6% para membresía Premium). Con una ejecución disciplinada del piloto de 3 establecimientos medianos durante los primeros 6 meses, ParkFinder sienta bases sólidas para escalar hacia 25 comercios y grandes centros comerciales en el segundo año de operación.

---

## 13. Referencias (Formato APA 7)

- Congreso Nacional de la República Dominicana. (2013). *Ley No. 172-13 que tiene por objeto la protección integral de los datos personales asentados en archivos, registros públicos, bancos de datos u otros medios técnicos de tratamiento de datos*. Gaceta Oficial.
- Dirección General de Impuestos Internos [DGII]. (2025). *Boletín Estadístico del Parque Vehicular de la República Dominicana*. https://dgii.gov.do/
- OpenCV Team. (2025). *OpenCV: Open Source Computer Vision Library Documentation*. https://opencv.org/
- Project Management Institute [PMI]. (2021). *Guía de los fundamentos para la dirección de proyectos (Guía del PMBOK)* (7.ª ed.). Project Management Institute.
- SpotHero. (2025). *SpotHero Parking Reservation Platform — Business Model Reference*. https://www.spothero.com/
- Ultralytics. (2025). *YOLOv8 Computer Vision Architecture Documentation*. https://docs.ultralytics.com/
