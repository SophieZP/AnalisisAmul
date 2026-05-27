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

El sistema está compuesto por **5 tipos de agentes** que interactúan en un mapa geográfico abstracto inspirado en la red logística real de AMUL en India.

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

### 2. 🚛 Agente Distribuidor Principal (Centro de Transporte)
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
Punto de consumo final. Agente "sumidero" donde termina el proceso y se miden los resultados.

**Estados:**

| Estado | Descripción |
|---|---|
| `Esperando Stock` | Inventario bajo |
| `Recibiendo` | Ingreso de producto y registro de métricas finales |
| `Venta / Exhibición` | Producto disponible para el consumidor |

**Transiciones:**
- `Esperando Stock → Recibiendo`: Cuando llega el despacho del distribuidor.
- `Recibiendo → Venta`: Tras verificar que el Tiempo Total < 32 horas.

**Reglas:**
- Calcula indicadores de éxito al recibir el producto.
- Busca mantener una disponibilidad de inventario **superior al 95%**.

---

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

```
Zona Rural (Productores) ──[1–4 h]──► Centros de Recolección
                                              │
                                       [4–6 h] (Ruta principal)
                                              │
                                              ▼
                                    Distribuidor Delhi
                                              │
                               ┌─────────────┼─────────────┐
                           [1–5 h]        [1–5 h]        [1–5 h]
                               │              │              │
                             Noida        Gurgaon        Faridabad
                          (Tienda Final) (Tienda Final) (Tienda Final)
```

### Reglas de conectividad
- Los agentes solo se mueven a través de los nodos definidos en la red.
- El flujo es unidireccional: **Productores → Recolección → Distribuidor → Tiendas**.

---

## 📊 Diagramas del Sistema

### Flujo de Información entre Agentes (Secuencia simplificada)

```
Productor         Camión (Dist. Principal)    Dist. Local       Tienda Final
    │                        │                      │                  │
    │── Lote (95%, 4°C) ───►│                      │                  │
    │                        │── Tránsito (4-6h) ──►│                  │
    │                        │   [Degradación]       │                  │
    │                        │                  Control Calidad         │
    │                        │                  ≥85% ─────────────────►│
    │◄── Retroalimentación ──│                  <85% → Rechazado       │
    │   (si lote rechazado)  │                      │                  │
    │                        │                      │── Despacho ─────►│
    │                        │                      │                  │
    │                        │                      │            Métricas Finales
```

---

## ⚙️ Tecnología y Herramientas

- **Paradigma:** Simulación Basada en Agentes (ABM — Agent-Based Modeling)
- **Enfoque:** MOBA (Multi-Object Based Architecture)
- **Metodología:** Análisis y Diseño de Sistemas

---

## 📁 Estructura del Proyecto

```
AMUL_MOBA/
│
├── README.md                   # Este archivo
├── docs/
│   ├── AMUL_MOBA.docx          # Documento base del proyecto
│   └── diagramas/              # Diagramas de secuencia y estados
│
├── src/
│   ├── agentes/
│   │   ├── productor.py        # Agente Productor
│   │   ├── camion.py           # Agente Distribuidor Principal
│   │   ├── distribuidor.py     # Agente Distribuidor Local
│   │   └── tienda.py           # Agente Tienda Final
│   ├── mundo/
│   │   ├── mapa.py             # Red geográfica AMUL
│   │   └── reglas.py           # Reglas del entorno
│   └── main.py                 # Punto de entrada de la simulación
│
└── resultados/
    └── metricas.csv            # Resultados de ejecución
```

---

## 🚀 Cómo Ejecutar la Simulación

```bash
# Clonar el repositorio
git clone https://github.com/usuario/AMUL_MOBA.git
cd AMUL_MOBA

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar la simulación
python src/main.py
```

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
- Metodología de Simulación Basada en Agentes (ABM)
- Cadena de frío en productos lácteos — FAO / OMS

---

> **Universidad Distrital Francisco José De Caldas**  
> Análisis y Diseño de Sistemas · 14 de mayo de 2026
