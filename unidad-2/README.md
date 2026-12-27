<div align="center">

<img src="../assets/logo-unl.png" alt="Universidad Nacional de Loja" width="210">

<br>

# 📗 CUADERNO DIGITAL DE SÍNTESIS

## DISEÑO DE CIRCUITOS

### Unidad 2 · Análisis de lógica secuencial con diseño clásico

<br>

**UNIVERSIDAD NACIONAL DE LOJA**  
**Carrera de Computación**  
**Segundo Ciclo · Paralelo A**

<br>

### 👨‍🎓 Sdier Emanuel Roblez Roblez

**Docente:** Ing. Luis Darío Sinche Cueva, Mg.  
**Período académico:** Septiembre 2026 – Marzo 2027

<br>

<p align="center">
  <img src="./assets/portada-unidad2.svg"
       width="100%"
       alt="Portada Diseño de Circuitos - Unidad 2">
</p>

---

> **Cuaderno académico digital de consulta, estudio y síntesis de la Unidad 2**

[🏠 Inicio del cuaderno](../README.md) |
[📘 Unidad 1](../README.md#indice)

</div>

---

<a id="indice"></a>

# 📑 Índice general

Este cuaderno digital reúne los conocimientos correspondientes al estudio de
los circuitos combinacionales de encaminamiento de datos y los circuitos
secuenciales.

El contenido se organiza mediante explicaciones teóricas, tablas, diagramas,
imágenes y ejemplos resueltos.

---

## 📚 Contenido por semanas

| Semana | Tema principal | Contenidos | Acceso |
|:---:|---|---|:---:|
| 🟢 **Semana 5** | Selección y codificación de datos | MUX, DEMUX, codificadores, decodificadores y displays | [**Abrir →**](./semana-5/README.md) |
| 🔵 **Semana 7** | Introducción a circuitos secuenciales | Latches SR y D, reloj y temporización | [**Abrir →**](./semana-7/README.md) |
| 🟠 **Semana 8** | Flip-flops | D, JK, T, tablas de excitación y diagramas temporales | [**Abrir →**](./semana-8/README.md) |
| 🔴 **Semana 9** | Diseño secuencial síncrono | Máquinas Moore y Mealy, diagramas de estados y detectores de secuencia | [**Abrir →**](./semana-9/README.md) |

> La semana 5 corresponde a la Unidad 1 según el sílabo, pero se incorpora
> en este cuaderno como antecedente para facilitar la comprensión
> de los siguientes contenidos.

---

## 📖 Material complementario

| Sección | Contenido | Acceso |
|---|---|:---:|
| 📚 **Resumen de la Unidad** | Síntesis de conceptos, fórmulas y tablas comparativas | [**Abrir →**](./resumen-unidad/README.md) |
| 🧩 **Ejemplos resueltos** | Ejercicios de aplicación desarrollados paso a paso | [**Abrir →**](./ejemplos-resueltos/README.md) |

---

# 🎯 Propósito del cuaderno

Comprender el funcionamiento de los circuitos digitales capaces de almacenar
información, conservar estados y responder de acuerdo con una secuencia
de entradas.

El aprendizaje integra los conocimientos adquiridos anteriormente sobre
lógica combinacional con nuevos elementos de memoria.

## Objetivos de aprendizaje

- Comprender los dispositivos de selección y distribución de datos.
- Diferenciar los circuitos combinacionales de los secuenciales.
- Analizar el funcionamiento de los latches.
- Comprender la importancia de la señal de reloj.
- Interpretar el funcionamiento de los flip-flops D, JK y T.
- Aplicar tablas características y de excitación.
- Construir e interpretar diagramas temporales.
- Comprender las máquinas de estados finitos.
- Diseñar circuitos secuenciales mediante los modelos Moore y Mealy.

---

# 🧠 ¿Qué es la lógica secuencial?

La lógica secuencial estudia circuitos cuyo comportamiento depende de las
entradas actuales y de la información almacenada en sus elementos de memoria.

A diferencia de los circuitos combinacionales, estos sistemas pueden recordar
estados anteriores.

```text
ESTADO SIGUIENTE =
función de las ENTRADAS ACTUALES y del ESTADO PRESENTE
```

Esta característica permite implementar sistemas como registros, contadores,
detectores de secuencia y unidades de control.

---

## ⚡ Diferencia entre lógica combinacional y secuencial

| Característica | Combinacional | Secuencial |
|---|---|---|
| Memoria | No almacena estados | Almacena estados |
| Comportamiento | Depende de las entradas actuales | Depende de las entradas y del estado |
| Reloj | No es necesario | Se utiliza en sistemas síncronos |
| Componentes | Compuertas lógicas | Compuertas y elementos de memoria |
| Ejemplos | Sumadores y multiplexores | Latches, flip-flops y contadores |

```mermaid
flowchart TD

    A["Circuitos digitales"]

    A --> B["Combinacionales"]
    A --> C["Secuenciales"]

    B --> D["Entradas actuales"]
    D --> E["Salida"]

    C --> F["Entradas y estado presente"]
    F --> G["Lógica combinacional"]
    G --> H["Memoria"]
    H --> F
    G --> I["Salida"]
```

---

# 🗺️ Ruta de aprendizaje

```mermaid
flowchart TD

    S5["🟢 SEMANA 5<br/>Selección y codificación"]

    S5 --> A["Multiplexores"]
    A --> B["Demultiplexores"]
    B --> C["Codificadores y decodificadores"]

    C --> S7["🔵 SEMANA 7<br/>Circuitos secuenciales"]

    S7 --> D["Realimentación"]
    D --> E["Latch SR"]
    E --> F["Latch D"]
    F --> G["Señal de reloj"]

    G --> S8["🟠 SEMANA 8<br/>Flip-flops"]

    S8 --> H["Flip-flop D"]
    H --> I["Flip-flop JK"]
    I --> J["Flip-flop T"]
    J --> K["Tablas de excitación"]

    K --> S9["🔴 SEMANA 9<br/>Diseño secuencial"]

    S9 --> L["Máquinas de estados"]
    L --> M["Moore y Mealy"]
    M --> N["Diagramas y tablas"]
    N --> O["Detector de secuencia"]
```

---

# 🟢 Semana 5

## Selección, distribución y codificación de datos

Esta semana estudia dispositivos combinacionales que permiten seleccionar,
encaminar y transformar información binaria.

### Contenidos principales

- multiplexores;
- demultiplexores;
- líneas de selección;
- codificadores de prioridad;
- decodificadores;
- código BCD;
- display de siete segmentos;
- circuitos integrados TTL;
- implementación de funciones mediante multiplexores;
- expansión de circuitos.

### 📖 Acceso

➡️ [**Estudiar Semana 5**](./semana-5/README.md)

---

# 🔵 Semana 7

## Introducción a los circuitos secuenciales

Se estudian los elementos básicos de memoria y la forma en que un circuito
puede conservar información mediante realimentación.

### Contenidos principales

- lógica combinacional y secuencial;
- realimentación;
- estado presente y estado siguiente;
- latch SR con NOR;
- latch SR con NAND;
- latch D;
- condiciones prohibidas;
- señal de reloj;
- frecuencia y periodo;
- ciclo de trabajo;
- tiempo de establecimiento y mantenimiento;
- temporizador NE555.

### 📖 Acceso

➡️ [**Estudiar Semana 7**](./semana-7/README.md)

---

# 🟠 Semana 8

## Flip-flops D, JK y T

Los flip-flops permiten almacenar un bit de información y actualizar su
estado mediante el flanco activo de una señal de reloj.

### Contenidos principales

- diferencia entre latch y flip-flop;
- flanco ascendente;
- flanco descendente;
- flip-flop D;
- flip-flop JK;
- flip-flop T;
- tablas características;
- tablas de excitación;
- entradas asíncronas PRE y CLR;
- conversiones entre flip-flops;
- diagramas temporales.

### 📖 Acceso

➡️ [**Estudiar Semana 8**](./semana-8/README.md)

---

# 🔴 Semana 9

## Análisis y diseño de circuitos secuenciales síncronos

Se aplican los conocimientos anteriores al diseño de sistemas capaces de
responder a diferentes estados y secuencias de entradas.

### Contenidos principales

- estado presente;
- estado siguiente;
- máquinas de estados finitos;
- modelo Moore;
- modelo Mealy;
- diagramas de estados;
- tablas de transición;
- asignación binaria de estados;
- mapas de Karnaugh;
- funciones de excitación;
- detector de secuencia 101;
- verificación del comportamiento lógico.

### 📖 Acceso

➡️ [**Estudiar Semana 9**](./semana-9/README.md)

---

# 📚 Resumen general de la Unidad

Esta sección reúne los conceptos fundamentales para facilitar el repaso
de los contenidos estudiados.

Incluye:

- cuadros comparativos;
- fórmulas esenciales;
- tablas características;
- tablas de excitación;
- conceptos de temporización;
- procedimientos de diseño secuencial.

➡️ [**Abrir Resumen de la Unidad 2**](./resumen-unidad/README.md)

---

# 🧩 Ejemplos resueltos

En esta sección se desarrollan ejercicios relacionados con:

- implementación de funciones mediante multiplexores;
- funcionamiento del latch SR;
- cálculo de frecuencia y ciclo de trabajo;
- análisis de flip-flops;
- división de frecuencia;
- detección de secuencias binarias.

➡️ [**Abrir Ejemplos Resueltos**](./ejemplos-resueltos/README.md)

---

# 📐 Fórmulas esenciales

## Frecuencia

```text
f = 1/T
```

## Período

```text
T = tH + tL
```

## Ciclo de trabajo

```text
D = (tH/T) × 100 %
```

## Flip-flop D

```text
Q siguiente = D
```

## Flip-flop JK

```text
Q siguiente = J·Q' + K'·Q
```

## Flip-flop T

```text
Q siguiente = T ⊕ Q
```

## Número máximo de estados con n flip-flops

```text
N = 2ⁿ
```

---

# ⚡ Procedimiento clásico de diseño secuencial

```mermaid
flowchart TD

    A["Definir el problema"]
    --> B["Identificar entradas y salidas"]

    B --> C["Determinar los estados"]

    C --> D["Construir el diagrama de estados"]

    D --> E["Elaborar la tabla de transiciones"]

    E --> F["Asignar códigos binarios"]

    F --> G["Seleccionar flip-flops"]

    G --> H["Obtener funciones de excitación"]

    H --> I["Simplificar mediante Karnaugh"]

    I --> J["Implementar el circuito"]

    J --> K["Simular y verificar"]
```

---

# 🔗 Relación entre la Unidad 1 y la Unidad 2

Los contenidos de ambas unidades se encuentran relacionados.

La Unidad 1 proporciona los conocimientos necesarios para representar
y simplificar circuitos combinacionales.

La Unidad 2 incorpora elementos de memoria que permiten desarrollar
circuitos con estados y comportamiento secuencial.

```text
UNIDAD 1
Lógica combinacional
        ↓
Compuertas lógicas
        ↓
Álgebra de Boole
        ↓
Mapas de Karnaugh
        ↓
UNIDAD 2
Elementos de memoria
        ↓
Flip-flops
        ↓
Máquinas de estados
```

---

# 📚 Referencias bibliográficas

- Universidad Nacional de Loja. Sílabo de Diseño de Circuitos.
- Material académico de Diseño de Circuitos, semanas 5 y 7.
- Carpinelli, J. D. (2023). *An Introduction to Digital Logic Design*. [Consultar libro](https://digitalcommons.njit.edu/oat/1/).
- Texas Instruments. [SN74LS138](https://www.ti.com/product/SN74LS138).
- Texas Instruments. [SN74LS148](https://www.ti.com/product/SN74LS148).
- Texas Instruments. [SN74LS153](https://www.ti.com/product/SN74LS153).
- Texas Instruments. [SN74LS47](https://www.ti.com/product/SN74LS47).
- Texas Instruments. [SN74LS74A](https://www.ti.com/product/SN74LS74A).
- Texas Instruments. [SN74LS76A](https://www.ti.com/product/SN74LS76A).
- Texas Instruments. [NE555](https://www.ti.com/product/NE555).

---

# 🤖 Declaración de uso de Inteligencia Artificial

Para la elaboración de este **Cuaderno Digital de Síntesis de la Unidad 2**
se utilizó Inteligencia Artificial como herramienta de apoyo durante el
proceso de consulta, organización y presentación del contenido.

Su utilización estuvo orientada principalmente a:

- organizar los temas establecidos en el sílabo;
- complementar la información correspondiente a las semanas 8 y 9;
- facilitar la comprensión de conceptos relacionados con circuitos secuenciales;
- apoyar la elaboración de diagramas SVG y Mermaid;
- estructurar los archivos Markdown;
- desarrollar ejemplos explicativos.

La información se contrastó con el material académico disponible,
el sílabo de la asignatura y fuentes técnicas de consulta.

> **Herramienta utilizada:** ChatGPT de OpenAI.  
> **Uso:** apoyo en investigación complementaria, organización,
> redacción y elaboración de recursos visuales.

La revisión, comprensión y publicación del contenido corresponden al estudiante.

---

# ✅ Conclusión

El aprendizaje de la lógica secuencial permite comprender cómo los sistemas
digitales almacenan información y modifican su comportamiento de acuerdo
con diferentes condiciones.

Los latches y flip-flops constituyen elementos fundamentales para el diseño
de sistemas con memoria, mientras que las máquinas de estados permiten
organizar y controlar las transiciones de un sistema digital.

Estos conocimientos complementan los fundamentos adquiridos durante la
Unidad 1 y fortalecen la capacidad de análisis y diseño de circuitos.

---

<div align="center">

# 🎓 CUADERNO DIGITAL DE SÍNTESIS

### Unidad 2 · Diseño de Circuitos

**Universidad Nacional de Loja**  
**Carrera de Computación**

### Sdier Emanuel Roblez Roblez

<br>

[⬆️ Volver al índice](#indice) |
[📘 Volver a la Unidad 1](../README.md#indice) |
[🏠 Inicio](../README.md)

</div>
