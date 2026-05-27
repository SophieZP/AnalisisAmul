<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d2/Amul_logo.svg/320px-Amul_logo.svg.png" width="140" alt="AMUL Logo"/>

# Simulación AMUL  
## Optimización de la Cadena de Suministro Lácteo

### Proyecto Final · Análisis y Diseño de Sistemas  
Universidad Distrital Francisco José de Caldas · Mayo 2026

<br>

<img src="https://img.shields.io/badge/Plataforma-NetLogo-4CAF50?style=for-the-badge" alt="NetLogo"/>
<img src="https://img.shields.io/badge/Paradigma-ABM%20%2F%20MOBA-2196F3?style=for-the-badge" alt="ABM"/>
<img src="https://img.shields.io/badge/Agentes-6%20Tipos-FF9800?style=for-the-badge" alt="Agentes"/>
<img src="https://img.shields.io/badge/Calidad%20Inicial-95%25-brightgreen?style=for-the-badge" alt="Calidad"/>
<img src="https://img.shields.io/badge/Tiempo%20Límite-32%20Horas-red?style=for-the-badge" alt="Tiempo"/>

<br><br>

> Modelo basado en agentes para analizar eficiencia, calidad y tiempos  
> dentro de una red cooperativa de distribución láctea inspirada en AMUL.

</div>

---


## 👥 Equipo

<div align="center">

| Nombre | Código |
|:---|:---:|
| Ana Sofía Villalobos Pérez | 20242020063 |
| William Stiven Rubio Gomez | 20242020066 |
| Stefany Daniela Morales Márquez | 20242020238 |
| Sofia Zambrano Paez | 20242020054 |
| Angel Andres Diaz Vergara | 20231020056 |

</div>

---

## 📌 Descripción del Proyecto

Este proyecto implementa una **simulación multi-agente (MOBA)** del proceso de transporte y distribución de leche dentro de la cadena de suministro de **AMUL**, una de las cooperativas lácteas más grandes del mundo, con sede en India.

La simulación modela el recorrido del producto desde las zonas rurales de producción hasta las tiendas finales de consumo, monitoreando en tiempo real variables críticas como **temperatura**, **calidad del producto** y **tiempos de entrega**.

<div align="center">
<img src="https://images.unsplash.com/photo-1550583724-b2692b85b150?w=800&q=80" width="75%" alt="Producción láctea rural"/>

*Zonas de producción láctea — origen de la cadena de suministro*
</div>

---

## ❓ Pregunta de Investigación

<div align="center">

> **¿Cómo optimizar el proceso de transporte de leche en la cadena de suministro de AMUL para minimizar los tiempos de transporte y evitar la pérdida de calidad (cadena de frío)?**

</div>

---

## 🎯 Objetivo General

Diseñar y ejecutar una simulación basada en agentes que permita identificar cuellos de botella logísticos, medir el impacto de fallos en la cadena de frío, y proponer estrategias de optimización para garantizar que el producto llegue a su destino final dentro de los estándares de calidad y tiempo establecidos.

---

## 🏗️ Arquitectura del Sistema

El sistema está compuesto por **6 tipos de agentes** que interactúan en un mapa geográfico abstracto inspirado en la red logística real de AMUL en India.

<div align="center">

```
🏡 Productores → 📦 Centros de Recolección → 🏭 Distribuidor Principal (Delhi) → 🏬 Distribuidores Locales → 🏪 Tiendas Finales
```

<img src="https://images.unsplash.com/photo-1581091012184-7cd5ef15b8f5?w=800&q=80" width="75%" alt="Transporte refrigerado de leche"/>

*Transporte refrigerado — pieza clave del mantenimiento de la cadena de frío*

</div>

### Relaciones principales

- **Productores** → Son la fuente de recolección local de leche.
- **Rutas de Camiones** → Transportan los productos lácteos entre nodos.
- **Distribuidores / Cooperativas** → Verifican la calidad del producto y organizan las rutas de transporte.

---

## 🤖 Agentes del Sistema

### 1. 🏡 Agente Productor

Representa el origen de la leche en las zonas rurales (Punjab, UP, Haryana).

<div align="center">

| Estado | Descripción |
|:---:|:---|
| `Inactivo` | Esperando el siguiente ciclo de producción |
| `Produciendo` | Generando el lote (Calidad = 95%, Temperatura = 4°C) |
| `Listo para Despacho` | Lote en centro de recolección esperando transporte |

</div>

**Transiciones:**
- `Inactivo → Produciendo`: Disparado por el reloj del sistema.
- `Produciendo → Listo para Despacho`: Al finalizar el proceso de ordeño y enfriamiento inicial.
- `Listo para Despacho → Inactivo`: Cuando un camión recoge el lote.

**Reglas:**
- Genera lotes de leche al inicio de la simulación o en intervalos definidos.
- Atributos iniciales del lote: **Temperatura = 4°C**, **Calidad = 95%**.
- Transfiere la propiedad del lote al camión cuando el Distribuidor Distrital llega al centro de recolección.

---

### 2. 🚛 Centro de Distribución Principal

Agente crítico para el mantenimiento de la cadena de frío. Transporta la leche hacia los distribuidores locales.

<div align="center">

| Estado | Descripción |
|:---:|:---|
| `Esperando Carga` | Estacionado en el centro de recolección |
| `En Tránsito` | Viajando hacia el distribuidor (se aplica degradación de calidad) |
| `En Alerta` | Temperatura > 4°C o tiempo excede el límite |
| `Entregando` | Descargando en el Distribuidor de Delhi |

</div>

**Reglas:**
- Se desplaza a velocidad constante de **50–60 km/h**.
- **Degradación Normal:** Por cada hora de trayecto, la calidad disminuye levemente.
- **Degradación en Alerta:** Si el transporte excede las 8 horas o la temperatura sube de 4°C, la calidad se degrada entre un **2% y 10%**.

---

### 3. 🏭 Agente Distribuidor Local

Nodo de distribución regional que asigna rutas hacia las tiendas finales.

<div align="center">

| Estado | Descripción |
|:---:|:---|
| `Recepción` | Momento de llegada del camión |
| `Control de Calidad` | Evaluación de parámetros (umbral: Calidad ≥ 85%) |
| `Almacenamiento` | Espera logística de 4–12 horas |
| `Despacho` | Envío a tiendas finales |
| `Rechazado` | Estado final para lotes que fallaron el control |

</div>

**Reglas:**
- `SI Calidad < 85%` → Lote marcado como **"Rechazado"** (retroalimentación negativa al productor).
- `SI Calidad ≥ 85%` → Lote aceptado para almacenamiento.
- Durante el almacenamiento (4–12 horas), la calidad puede disminuir entre **1% y 3%**.
- Asigna rutas a Noida, Gurgaon y Faridabad según demanda.

---

### 4. 🏪 Agente Tienda Final

Punto de consumo final. Agente "sumidero" donde termina el proceso y se miden los resultados del sistema.

<div align="center">

| Estado | Descripción |
|:---:|:---|
| `Esperando Stock` | Inventario bajo o sin disponibilidad de producto |
| `Recibiendo` | Recepción del lote y validación de métricas |
| `Venta / Exhibición` | Producto aprobado y disponible para el consumidor |

<img src="https://images.unsplash.com/photo-1563636619-e9143da7973b?w=800&q=80" width="75%" alt="Centro de distribución láctea"/>

*Centro de distribución — punto crítico de control de calidad*

</div>

**Reglas:**
- Verifica que el lote mantenga: `calidad >= 85`, `temperatura <= 8°C`, `tiempo-total < 32 horas`.
- Calcula indicadores finales: disponibilidad, lotes aceptados/rechazados, tiempo promedio, pérdida de calidad.
- Mantiene una disponibilidad de inventario superior al **95%**.

---

### 5. 📦 Agente Lote

Representa la unidad de leche que se desplaza a través de toda la cadena de suministro.

<div align="center">

| Atributo | Descripción |
|:---:|:---|
| `calidad` | Porcentaje de calidad del producto |
| `temperatura` | Temperatura actual del lote |
| `tiempo-total` | Tiempo acumulado desde la producción |
| `estado` | Estado actual: en tránsito, aceptado o rechazado |
| `destino` | Nodo destino asignado dentro de la red logística |

</div>

**Reglas de degradación:**
- Si la temperatura supera el límite permitido, la calidad disminuye progresivamente.
- Si el tiempo total excede las 32 horas, el lote puede ser rechazado automáticamente.
- Cada transición entre agentes incrementa `tiempo-total`.

---

### 6. 🚐 Agente Vehículo

Transporta los lotes entre los diferentes nodos de la cadena logística.

<div align="center">

| Estado | Descripción |
|:---:|:---|
| `inactivo` | Disponible sin carga asignada |
| `en-recorrido` | Transportando un lote hacia un destino |

</div>

**Reglas:**
- Solo puede transportar un lote a la vez.
- Mientras está en recorrido: aumenta `tiempo-total` y puede modificar la temperatura por fallos logísticos.
- Al llegar al destino: entrega el lote y cambia a estado `inactivo`.

---

## 📏 Métricas de Éxito y Fallo

<div align="center">

| Resultado | Condición |
|:---:|:---|
| ✅ **Éxito** | Tiempo Total < 32 horas **Y** Calidad Final > 80% |
| ❌ **Fallo** | Tiempo Total ≥ 32 horas **O** Calidad Final ≤ 80% |

</div>

---

## 🗺️ Mapa y Entorno

<div align="center">

> **1 unidad de simulación = 1 hora real**

| Tramo | Tiempo estimado |
|:---|:---:|
| Zona Rural → Centro de Recolección | 1 – 4 horas |
| Centro de Recolección → Distribuidor Delhi | 4 – 6 horas |
| Distribuidor Delhi → Tiendas (Noida, Gurgaon, Faridabad) | 1 – 5 horas |

</div>

**Reglas de conectividad:**
- Los agentes solo se mueven a través de los nodos definidos en la red.
- El flujo es unidireccional: **Productores → Recolección → Distribuidor → Tiendas**.

---

## ⚙️ Tecnología y Herramientas

<div align="center">

| Ítem | Detalle |
|:---:|:---:|
| **Paradigma** | Simulación Basada en Agentes (ABM) |
| **Plataforma** | NetLogo |
| **Enfoque** | MOBA (Multi-Object Based Architecture) |
| **Metodología** | Análisis y Diseño de Sistemas |

</div>

---

## 📁 Estructura del Proyecto

```
AMUL_MOBA/
│
├── README.md
├── docs/
│   ├── AMUL_MOBA.docx
│   └── diagramas/
│       ├── red_geografica.png
│       ├── diagrama_secuencia.png
│       ├── modelos_estado.png
│       └── diagrama_global.png
│
├── simulacion/
│   └── AMUL_MOBA.nlogo
│
└── resultados/
    └── metricas.csv
```

---

## 🚀 Cómo Ejecutar la Simulación

1. Descargar e instalar **[NetLogo](https://ccl.northwestern.edu/netlogo/)**.
2. Abrir el archivo `simulacion/AMUL_MOBA.nlogo`.
3. Configurar los parámetros iniciales en la interfaz (número de productores, velocidad de camiones, etc.).
4. Presionar **Setup** para inicializar el entorno.
5. Presionar **Go** para correr la simulación.
6. Observar las métricas en los monitores de calidad, tiempo y tasa de rechazo.

---

## 📈 Resultados Esperados

Al finalizar la simulación se generan los siguientes indicadores por cada lote procesado:

<div align="center">

| Indicador | Descripción |
|:---|:---|
| ⏱️ Tiempo total de tránsito | Horas desde productor hasta tienda |
| 🧪 Calidad final del producto | Porcentaje al llegar a la tienda |
| 🚫 Tasa de rechazo | Lotes rechazados en distribuidores locales |
| 📦 Disponibilidad de inventario | Porcentaje de disponibilidad en tiendas finales |
| 🌡️ Puntos críticos de degradación | Nodos con mayor pérdida en la cadena de frío |

</div>

---

## 📚 Referencias

- Cooperativa AMUL — [amul.com](https://www.amul.com)
- NetLogo — [ccl.northwestern.edu/netlogo](https://ccl.northwestern.edu/netlogo/)
- Metodología de Simulación Basada en Agentes (ABM)
- Cadena de frío en productos lácteos — FAO / OMS

---

<div align="center">

**Universidad Distrital Francisco José De Caldas**  
Análisis y Diseño de Sistemas · Mayo 2026

</div>
