# Simulación AMUL

## Presentado por

* Ana Sofía Villalobos Pérez — 20242020063
* William Stiven Rubio Gómez — 20242020066
* Stefany Daniela Morales Márquez — 20242020238
* Sofia Zambrano Paez — 20242020054
* Angel Andrés Díaz Vergara — 20231020056

---

## Universidad

**Universidad Distrital Francisco José de Caldas**
**Asignatura:** Análisis y Diseño de Sistemas
**Fecha:** 14 de mayo de 2026

---

# Simulación de la Cadena de Suministro de AMUL

## Pregunta de investigación

¿Cómo optimizar el proceso de recolección y transporte de leche en la cadena de suministro de AMUL para minimizar los tiempos de transporte y evitar la pérdida de calidad asociada a la cadena de frío?

---

# Agentes del sistema

Los agentes definidos en la simulación buscan representar las estaciones de trabajo de AMUL y analizar variables como tiempo de transporte, calidad del producto y eficiencia logística.

* **Productores:** Representan la recolección local de leche.
* **Ruta de distribucion principal** Encargados del transporte de productos lácteos.
* **Distribuidores o cooperativas:** Supervisan la calidad del producto y organizan las rutas de transporte.
* **Vehiculos** Representa los vehiculos de distribucion que cuentan con caracteristicas propias.
* **Tienda final** Representan la entrega final de la leche.

---

# Estructuras de datos auxiliares
* **Leche** Datos que se comparten entre las clases entre los agentes.

## Sitios de producción

Lugar donde inicia el recorrido del producto. En esta etapa pueden variar:

* Tiempo de producción
* Calidad inicial del producto

---

## Rutas

Representan:

* Distancias recorridas
* Velocidad de transporte
* Camiones encargados del traslado

---

## Distribuidor principal

Recibe los productos y los redistribuye hacia distribuidores locales para:

* Medir capacidad logística
* Analizar tiempos
* Optimizar el proceso

---

## Distribuidor local

Recibe los productos y los organiza para el despacho hacia las tiendas finales.

---

## Tienda final

Punto final del proceso donde se evalúan:

* Estado final de la leche
* Tiempo total de transporte
* Calidad final del producto

---

# Modelos de estados de los agentes

## 1. Agente Productor

Gestiona el inicio del ciclo de vida del producto.

### Estados

* **Inactivo:** Esperando el siguiente ciclo de producción.
* **Produciendo:** Generación del lote de leche con calidad inicial del 95% y temperatura de 4 °C.
* **Listo para despacho:** El lote espera transporte en el centro de recolección.

### Transiciones

* De *Inactivo* a *Produciendo*: activado por el reloj del sistema.
* De *Produciendo* a *Listo para despacho*: al finalizar el proceso de ordeño y enfriamiento.
* De *Listo para despacho* a *Inactivo*: cuando un camión recoge el lote.

---

## 2. Agente Distribuidor Principal

Encargado del transporte y mantenimiento de la cadena de frío.

### Estados

* **Esperando carga:** estacionado en el centro de recolección.
* **En tránsito:** viajando hacia el distribuidor.
* **En alerta:** cuando la temperatura supera los 4 °C o el tiempo excede el límite permitido.
* **Entregando:** descarga en el distribuidor principal.

### Transiciones

* De *Esperando carga* a *En tránsito*: al recibir el lote.
* De *En tránsito* a *En alerta*: si fallan los sensores de frío.
* De *En tránsito* o *En alerta* a *Entregando*: al llegar al destino.

---

## 3. Agente Distribuidor Local

Gestiona la aceptación y distribución hacia las tiendas finales.

### Estados

* **Recepción**
* **Control de calidad**
* **Almacenamiento**
* **Despacho**
* **Rechazo**

### Transiciones

* De *Recepción* a *Control de calidad*: inmediatamente después de recibir el transporte.
* De *Control de calidad* a *Almacenamiento*: si la calidad cumple los estándares.
* De *Control de calidad* a *Rechazo*: si la calidad es insuficiente.
* De *Almacenamiento* a *Despacho*: según la demanda de las tiendas.

---

## 4. Agente Tienda Final

Representa el punto de consumo.

### Estados

* **Esperando stock**
* **Recibiendo**
* **Venta/Exhibición**

### Transiciones

* De *Esperando stock* a *Recibiendo*: cuando llega el despacho.
* De *Recibiendo* a *Venta/Exhibición*: tras verificar que el tiempo total es menor a 32 horas.

---

# Reglas del sistema

## 1. Reglas del Agente Productor

Representa el origen de la leche en zonas rurales como Punjab, Uttar Pradesh y Haryana.

### Reglas

* Cada productor genera lotes de leche en intervalos definidos.
* Los lotes inician con:

  * Temperatura: 4 °C
  * Calidad: 95%
* Cuando llega un distribuidor, el productor transfiere el lote al camión.

---

## 2. Reglas del Agente Distribuidor Principal

Responsable del transporte y mantenimiento de la cadena de frío.

### Reglas

#### Regla de movimiento

Los camiones se desplazan a velocidades entre 50 y 60 km/h.

#### Regla de degradación

* **Estado normal:** la calidad disminuye ligeramente por cada hora de trayecto.
* **Estado de alerta:** si el tiempo supera las 8 horas o la temperatura supera los 4 °C, la calidad disminuye entre un 2% y un 10%.

#### Regla de destino

Al llegar al distribuidor local, el camión entrega el lote y queda disponible para otra ruta.

---

## 3. Reglas del Agente Distribuidor Local

Nodo encargado de distribuir hacia las tiendas finales.

### Reglas

#### Verificación de calidad

* Si la calidad es menor al 85%, el lote es rechazado.
* Si la calidad es mayor o igual al 85%, el lote es aceptado.

#### Almacenamiento

El producto permanece entre 4 y 12 horas en almacenamiento. Durante este tiempo la calidad puede disminuir entre un 1% y un 3%.

#### Despacho

Los lotes se asignan a rutas según la demanda de ciudades como:

* Noida
* Gurgaon
* Faridabad

---

## 4. Reglas del Agente Tienda Final

Punto final del sistema donde se evalúan los resultados.

### Reglas

#### Evaluación final

##### Éxito

* Tiempo total menor a 32 horas.
* Calidad final superior al 80%.

##### Falla

* Tiempo superior a 32 horas.
* Calidad inferior al 80%.

#### Inventario

La tienda debe mantener disponibilidad superior al 95%.

---

# Reglas del entorno o “mundo”

Definen las limitaciones espaciales y temporales del sistema.

## Conectividad

Los agentes solo pueden moverse entre los siguientes nodos:

```text
Productores → Centros de Recolección → Distribuidor Delhi → Tiendas Finales
```

---

## Escala temporal

```text
1 unidad de simulación = 1 hora real
```

---

## Geografía de AMUL

### Rutas rurales

```text
Productores → Recolección: 1 a 4 horas
```

### Ruta principal

```text
Recolección → Delhi: 4 a 6 horas
```

### Rutas urbanas

```text
Delhi → Tiendas Finales: 1 a 5 horas
```

---

# Estructura general del mundo

El mapa abstracto de la simulación representa una red logística jerárquica compuesta por:

1. Productores rurales.
2. Centros de recolección.
3. Distribuidor principal en Delhi.
4. Distribuidores locales.
5. Tiendas finales.

Cada nodo interactúa mediante rutas de transporte que afectan:

* Tiempo total de entrega.
* Calidad de la leche.
* Conservación de la cadena de frío.
* Eficiencia logística general.
