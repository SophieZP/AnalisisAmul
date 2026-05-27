# 🥛 Simulación AMUL — Optimización de Cadena de Suministro Lácteo

> Proyecto Final · Análisis y Diseño de Sistemas  
> Universidad Distrital Francisco José De Caldas · Mayo 2026

---

## 👥 Equipo

| Nombre | Código |
|---|---|
| Ana Sofía Villalobos Pérez | 20242020063 |
| William Stiven Rubio Gomez | 20242020066 |
| Stefany Daniela Morales Márquez | 20242020238 |
| Sofia Zambrano Paez | 20242020054 |
| Angel Andres Diaz Vergara | 20231020056 |

---

## 📌 Descripción del Proyecto

Este proyecto implementa una **simulación multi-agente (MOBA)** del proceso de transporte y distribución de leche dentro de la cadena de suministro de **AMUL**, una de las cooperativas lácteas más grandes del mundo, con sede en India.

La simulación modela el recorrido del producto desde las zonas rurales de producción hasta las tiendas finales de consumo, monitoreando en tiempo real variables críticas como **temperatura**, **calidad del producto** y **tiempos de entrega**.

---

## ❓ Pregunta de Investigación

> **¿Cómo optimizar el proceso de transporte de leche en la cadena de suministro de AMUL para minimizar los tiempos de transporte y evitar la pérdida de calidad (cadena de frío)?**

---

## 🎯 Objetivo General

Diseñar y ejecutar una simulación basada en agentes que permita identificar cuellos de botella logísticos, medir el impacto de fallos en la cadena de frío, y proponer estrategias de optimización para garantizar que el producto llegue a su destino final dentro de los estándares de calidad y tiempo establecidos.

---

## 🏗️ Arquitectura del Sistema

El sistema está compuesto por **6 tipos de agentes** que interactúan en un mapa geográfico abstracto inspirado en la red logística real de AMUL en India.

```
Productores → Centros de Recolección → Distribuidor Principal (Delhi) → Distribuidores Locales → Tiendas Finales
```

### Relaciones principales

- **Productores** → Son la fuente de recolección local de leche.
- **Rutas de Camiones** → Transportan los productos lácteos entre nodos.
- **Distribuidores / Cooperativas** → Verifican la calidad del producto y organizan las rutas de transporte.

---

## 🤖 Agentes del Sistema

### 1. 🏡 Agente Productor
Representa el origen de la leche en las zonas rurales (Punjab, UP, Haryana).

**Estados:**

| Estado | Descripción |
|---|---|
| `Inactivo` | Esperando el siguiente ciclo de producción |
| `Produciendo` | Generando el lote (Calidad = 95%, Temperatura = 4°C) |
| `Listo para Despacho` | Lote en centro de recolección esperando transporte |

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

**Estados:**

| Estado | Descripción |
|---|---|
| `Esperando Carga` | Estacionado en el centro de recolección |
| `En Tránsito` | Viajando hacia el distribuidor (se aplica degradación de calidad) |
| `En Alerta` | Temperatura > 4°C o tiempo excede el límite |
| `Entregando` | Descargando en el Distribuidor de Delhi |

**Transiciones:**
- `Esperando Carga → En Tránsito`: Al recibir el lote del productor.
- `En Tránsito → En Alerta`: Si los sensores de frío fallan.
- `En Tránsito / En Alerta → Entregando`: Al llegar a la coordenada destino.

**Reglas:**
- Se desplaza a velocidad constante de **50–60 km/h**.
- **Degradación Normal:** Por cada hora de trayecto, la calidad disminuye levemente.
- **Degradación en Alerta:** Si el transporte excede las 8 horas o la temperatura sube de 4°C, la calidad se degrada entre un **2% y 10%**.

---

### 3. 🏭 Agente Distribuidor Local
Nodo de distribución regional que asigna rutas hacia las tiendas finales.

**Estados:**

| Estado | Descripción |
|---|---|
| `Recepción` | Momento de llegada del camión |
| `Control de Calidad` | Evaluación de parámetros (umbral: Calidad ≥ 85%) |
| `Almacenamiento` | Espera logística de 4–12 horas |
| `Despacho` | Envío a tiendas finales |
| `Rechazado` | Estado final para lotes que fallaron el control |

**Transiciones:**
- `Recepción → Control de Calidad`: Inmediato al llegar el transporte.
- `Control de Calidad → Almacenamiento`: Si se aprueban los estándares.
- `Control de Calidad → Rechazado`: Si la calidad es insuficiente.
- `Almacenamiento → Despacho`: Disparado por demanda de las tiendas.

**Reglas:**
- `SI Calidad < 85%` → Lote marcado como **"Rechazado"** (retroalimentación negativa al productor).
- `SI Calidad ≥ 85%` → Lote aceptado para almacenamiento.
- Durante el almacenamiento (4–12 horas), la calidad puede disminuir entre **1% y 3%**.
- Asigna rutas a Noida, Gurgaon y Faridabad según demanda.

---
### 4. 🏪 Agente Tienda Final

Punto de consumo final. Agente "sumidero" donde termina el proceso y se miden los resultados del sistema, tomando como referencia la calidad inicial definida por el productor y las condiciones mantenidas durante toda la cadena logística.

**Estados:**

| Estado               | Descripción                                                             |
| -------------------- | ----------------------------------------------------------------------- |
| `Esperando Stock`    | Inventario bajo o sin disponibilidad de producto                        |
| `Recibiendo`         | Recepción del lote enviado por el distribuidor y validación de métricas |
| `Venta / Exhibición` | Producto aprobado y disponible para el consumidor                       |

**Transiciones:**

* `Esperando Stock → Recibiendo`: Cuando llega un vehículo con un lote proveniente del distribuidor.
* `Recibiendo → Venta`: Cuando el lote cumple las condiciones mínimas de calidad y conservación.
* `Recibiendo → Esperando Stock`: Si el lote es rechazado por deterioro o incumplimiento de tiempo.

**Reglas:**

* Verifica que el lote mantenga:

  * `calidad >= 85`
  * `temperatura <= 8°C`
  * `tiempo-total < 32 horas`
* Calcula indicadores finales del sistema:

  * porcentaje de disponibilidad
  * lotes aceptados/rechazados
  * tiempo promedio de entrega
  * pérdida de calidad acumulada
* Mantiene una disponibilidad de inventario superior al **95%**.
* El lote recibido conserva la información generada desde el productor:

  * calidad inicial
  * temperatura inicial
  * tiempo acumulado
  * historial de tránsito

---

### 5. 📦 Agente Lote

Representa la unidad de leche que se desplaza a través de toda la cadena de suministro. Este agente no toma decisiones autónomas; funciona como la entidad transportada y evaluada por los demás agentes del sistema.

El lote es creado inicialmente por el productor con condiciones óptimas:

* `calidad = 95`
* `temperatura = 4°C`

A partir de ese momento, sus atributos cambian dependiendo:

* del tiempo transcurrido,
* las condiciones de transporte,
* retrasos logísticos,
* y fallos en refrigeración.

**Atributos:**

| Atributo       | Descripción                                      |
| -------------- | ------------------------------------------------ |
| `calidad`      | Porcentaje de calidad del producto               |
| `temperatura`  | Temperatura actual del lote                      |
| `tiempo-total` | Tiempo acumulado desde la producción             |
| `estado`       | Estado actual: en tránsito, aceptado o rechazado |
| `destino`      | Nodo destino asignado dentro de la red logística |

**Comportamiento dentro del sistema:**

* El productor crea el lote.
* El vehículo lo transporta entre nodos.
* Los centros de acopio y procesamiento evalúan sus condiciones.
* El distribuidor decide su envío.
* La tienda determina si el producto puede llegar al consumidor final.

**Reglas de degradación:**

* Si la temperatura supera el límite permitido:

  * la calidad disminuye progresivamente.
* Si el tiempo total excede las 32 horas:

  * el lote puede ser rechazado automáticamente.
* Cada transición entre agentes incrementa `tiempo-total`.

---

### 6. 🚐 Agente Vehículo

Transporta los lotes entre los diferentes nodos de la cadena logística. Su función es garantizar que las condiciones del lote permanezcan estables durante el recorrido, especialmente la temperatura y el tiempo de entrega.

El vehículo interactúa directamente con los lotes creados por el productor y actualizados por cada agente de la red.

**Estados:**

| Estado         | Descripción                            |
| -------------- | -------------------------------------- |
| `inactivo`     | Disponible sin carga asignada          |
| `en-recorrido` | Transportando un lote hacia un destino |

**Atributos:**

| Atributo  | Descripción                     |
| --------- | ------------------------------- |
| `estado`  | Estado operativo del vehículo   |
| `carga`   | Referencia al lote transportado |
| `destino` | Nodo destino actual             |

**Reglas:**

* Solo puede transportar un lote a la vez.
* Mientras el vehículo está en recorrido:

  * aumenta `tiempo-total` del lote,
  * puede modificar la temperatura dependiendo de fallos logísticos.
* Si el tiempo de transporte es demasiado alto:

  * la calidad del lote disminuye.
* Al llegar al destino:

  * entrega el lote,
  * cambia a estado `inactivo`.

**Relación con el lote:**

* El vehículo nunca crea lotes.
* Solo mueve y actualiza el estado del lote recibido desde otros agentes.
* Mantiene la continuidad del flujo iniciado por el productor.

```


## 📏 Métricas de Éxito y Fallo

| Resultado | Condición |
|---|---|
| ✅ **Éxito** | Tiempo Total < 32 horas **Y** Calidad Final > 80% |
| ❌ **Fallo** | Tiempo Total ≥ 32 horas **O** Calidad Final ≤ 80% |

---

## 🗺️ Mapa y Entorno (Reglas del Mundo)

El "mundo" de la simulación define las restricciones espaciales y temporales donde los agentes interactúan.

### Escala de tiempo
> **1 unidad de simulación = 1 hora real**

### Geografía de la red AMUL

| Tramo | Tiempo estimado |
|---|---|
| Zona Rural → Centro de Recolección | 1 – 4 horas |
| Centro de Recolección → Distribuidor Delhi | 4 – 6 horas |
| Distribuidor Delhi → Tiendas (Noida, Gurgaon, Faridabad) | 1 – 5 horas |

### Reglas de conectividad
- Los agentes solo se mueven a través de los nodos definidos en la red.
- El flujo es unidireccional: **Productores → Recolección → Distribuidor → Tiendas**.

---

## 📊 Diagramas del Sistema

> Los diagramas se encuentran como imágenes en la carpeta `docs/diagramas/`:

| Diagrama | Archivo |
|---|---|
| Red Geográfica AMUL en India | `docs/diagramas/red_geografica.png` |
| Flujo de Información entre Agentes (Secuencia) | `docs/diagramas/diagrama_secuencia.png` |
| Modelos de Estado por Agente | `docs/diagramas/modelos_estado.png` |
| Diagrama Global del Sistema | `docs/diagramas/diagrama_global.png` |

---

## ⚙️ Tecnología y Herramientas

- **Paradigma:** Simulación Basada en Agentes (ABM — Agent-Based Modeling)
- **Plataforma:** NetLogo
- **Enfoque:** MOBA (Multi-Object Based Architecture)
- **Metodología:** Análisis y Diseño de Sistemas

---

## 📁 Estructura del Proyecto

```
AMUL_MOBA/
│
├── README.md                        # Este archivo
├── docs/
│   ├── AMUL_MOBA.docx               # Documento base del proyecto
│   └── diagramas/
│       ├── red_geografica.png
│       ├── diagrama_secuencia.png
│       ├── modelos_estado.png
│       └── diagrama_global.png
│
├── simulacion/
│   └── AMUL_MOBA.nlogo              # Modelo principal en NetLogo
│
└── resultados/
    └── metricas.csv                 # Resultados de ejecución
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

- **Tiempo total de tránsito** (horas, desde productor hasta tienda)
- **Calidad final del producto** (% al llegar a la tienda)
- **Tasa de rechazo** en los distribuidores locales
- **Disponibilidad de inventario** en tiendas finales
- **Puntos críticos de degradación** en la cadena de frío

---

## 📚 Referencias

- Cooperativa AMUL — [amul.com](https://www.amul.com)
- NetLogo — [ccl.northwestern.edu/netlogo](https://ccl.northwestern.edu/netlogo/)
- Metodología de Simulación Basada en Agentes (ABM)
- Cadena de frío en productos lácteos — FAO / OMS

---

> **Universidad Distrital Francisco José De Caldas**  
> Análisis y Diseño de Sistemas · 14 de mayo de 2026
