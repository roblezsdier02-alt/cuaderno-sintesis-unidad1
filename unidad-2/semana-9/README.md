<div align="center">

# 🔴 SEMANA 9

## Análisis y diseño de circuitos secuenciales síncronos

**Diseño de Circuitos — Cuaderno Digital de Síntesis**

[🏠 Inicio](../../README.md) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[⬅ Semana 8](../semana-8/README.md)

</div>

---

<a id="contenido"></a>

# 📑 Contenido

1. [Introducción](#introduccion)
2. [Circuitos secuenciales síncronos](#sincronos)
3. [Máquinas de estados finitos](#fsm)
4. [Modelo Moore](#moore)
5. [Modelo Mealy](#mealy)
6. [Comparación Moore y Mealy](#comparacion)
7. [Análisis de circuitos secuenciales](#analisis)
8. [Procedimiento de diseño](#diseno)
9. [Detector de secuencia 101](#detector)
10. [Implementación mediante compuertas](#implementacion)
11. [Verificación del funcionamiento](#verificacion)
12. [Detector mediante modelo Moore](#alternativa)
13. [Aplicaciones](#aplicaciones)
14. [Resumen y conclusión](#resumen)

---

<a id="introduccion"></a>

# 1. Introducción

Los circuitos secuenciales permiten desarrollar sistemas digitales cuyo
comportamiento depende de las entradas actuales y de la información
almacenada en estados anteriores.

Durante esta semana se integran los conocimientos adquiridos
en las semanas anteriores:

- circuitos combinacionales;
- álgebra de Boole;
- mapas de Karnaugh;
- elementos de memoria;
- señales de reloj;
- flip-flops D, JK y T;
- tablas características y de excitación.

La combinación de estos conocimientos permite diseñar circuitos digitales
capaces de reconocer secuencias, controlar operaciones y conservar
información sobre su comportamiento.

---

<a id="sincronos"></a>

# 2. Circuitos secuenciales síncronos

Un circuito secuencial síncrono utiliza una señal de reloj común
para coordinar las actualizaciones del estado.

Sus principales componentes son:

- entradas externas;
- lógica combinacional;
- elementos de memoria;
- señal de reloj;
- salidas;
- mecanismos de inicialización.

<p align="center">
  <img src="../assets/combinacional-secuencial.svg"
       width="100%"
       alt="Estructura de circuitos combinacionales y secuenciales">
</p>

## 2.1. Estado presente

Representa la información almacenada actualmente
en los elementos de memoria.

```text
Q = Estado presente
```

## 2.2. Estado siguiente

Representa el estado que se almacenará después
del siguiente flanco activo.

```text
Q⁺ = Estado siguiente
```

De manera general:

$$Q^{+}=f(Q,X)$$

Donde:

- Q representa el estado presente.
- X representa las entradas externas.
- Q⁺ representa el estado siguiente.

## 2.3. Componentes del circuito

```mermaid
flowchart LR

    X["Entradas X"] --> L["Lógica combinacional"]

    L --> M["Registro de estado"]

    M -->|Estado Q| L

    CLK["Reloj"] --> M

    L --> Z["Salidas Z"]
```

Los flip-flops almacenan el estado, mientras que las compuertas
lógicas determinan las transiciones y las salidas.

---

<a id="fsm"></a>

# 3. Máquinas de estados finitos

Una máquina de estados finitos, conocida como FSM
(Finite State Machine), es un modelo matemático que permite
representar el funcionamiento de un sistema mediante
un conjunto limitado de estados.

## 3.1. Elementos principales

| Elemento | Descripción |
|---|---|
| Estado | Información que el sistema conserva actualmente |
| Estado inicial | Estado desde el cual comienza el funcionamiento |
| Entrada | Señal que recibe el sistema |
| Transición | Cambio de un estado hacia otro |
| Salida | Resultado generado por el sistema |
| Reloj | Señal que coordina las actualizaciones de estado |

## 3.2. Representación de estados

Los estados pueden identificarse mediante nombres simbólicos:

```text
S0
S1
S2
S3
```

Posteriormente se asignan códigos binarios para poder
representarlos utilizando flip-flops.

| Estado | Código binario |
|:---:|:---:|
| S0 | 00 |
| S1 | 01 |
| S2 | 10 |
| S3 | 11 |

## 3.3. Número de flip-flops necesarios

Para representar N estados mediante codificación binaria:

$$n=\lceil\log_2(N)\rceil$$

Donde:

- N representa el número de estados.
- n representa el número mínimo de flip-flops.
- El resultado se redondea hacia el entero superior.

| Número de estados | Flip-flops mínimos |
|:---:|:---:|
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 a 8 | 3 |
| 9 a 16 | 4 |

Los códigos que no representan estados válidos pueden
utilizarse durante la simplificación o definirse para
permitir la recuperación del circuito.

La elección depende de los requisitos de diseño.

---

<a id="moore"></a>

# 4. Máquina de estados Moore

En una máquina de estados Moore, la salida depende
únicamente del estado presente.

Su expresión general es:

$$Z=g(Q)$$

Aunque las entradas pueden determinar las transiciones,
no intervienen directamente en la función de salida.

## 4.1. Ejemplo de representación

```mermaid
stateDiagram-v2

    [*] --> S0

    state "S0 / Z=0" as S0
    state "S1 / Z=1" as S1

    S0 --> S0: X=0
    S0 --> S1: X=1

    S1 --> S0: X=0
    S1 --> S1: X=1
```

En este modelo:

- S0 produce una salida Z=0.
- S1 produce una salida Z=1.
- La entrada determina el estado siguiente.

## 4.2. Características

- La salida depende del estado almacenado.
- La salida lógica cambia como consecuencia de una transición de estado.
- Puede requerir más estados que una implementación Mealy equivalente.
- Facilita la identificación de las salidas asociadas a cada estado.

---

<a id="mealy"></a>

# 5. Máquina de estados Mealy

En una máquina de estados Mealy, la salida depende del estado
presente y de las entradas actuales.

Su expresión general es:

$$Z=g(Q,X)$$

Las salidas pueden cambiar cuando varían las entradas,
incluso antes del siguiente flanco de reloj.

## 5.1. Ejemplo de representación

```mermaid
stateDiagram-v2

    [*] --> S0

    S0 --> S0: 0/0
    S0 --> S1: 1/0

    S1 --> S0: 0/1
    S1 --> S1: 1/0
```

En las transiciones se utiliza la notación:

```text
Entrada / Salida
```

Por ejemplo:

```text
0/1
```

Significa que, cuando la entrada sea 0 en el estado correspondiente,
la salida será 1.

## 5.2. Características

- La salida depende del estado y de la entrada.
- Puede responder a cambios de entrada sin esperar otro flanco.
- En determinados diseños requiere menos estados.
- Deben considerarse los retardos y posibles transitorios de salida.

---

<a id="comparacion"></a>

# 6. Comparación entre Moore y Mealy

<p align="center">
  <img src="../assets/moore-mealy.svg"
       width="100%"
       alt="Comparación entre máquinas Moore y Mealy">
</p>

| Característica | Moore | Mealy |
|---|---|---|
| Función de salida | Z=g(Q) | Z=g(Q,X) |
| Dependencia | Estado presente | Estado y entrada |
| Representación | Salida dentro del estado | Salida en las transiciones |
| Número de estados | Puede requerir más | Puede requerir menos |
| Respuesta de salida | Asociada al estado alcanzado | Puede responder directamente a la entrada |

La elección del modelo depende de las características
y necesidades del sistema que se desea implementar.

---

<a id="analisis"></a>

# 7. Análisis de circuitos secuenciales

Analizar un circuito secuencial significa determinar su
comportamiento a partir de una implementación existente.

## Procedimiento de análisis

1. Identificar las entradas y salidas.
2. Identificar los flip-flops utilizados.
3. Obtener las ecuaciones de excitación.
4. Aplicar las ecuaciones características.
5. Calcular los estados siguientes.
6. Construir la tabla de estados.
7. Construir el diagrama de estados.
8. Interpretar y verificar el comportamiento.

```mermaid
flowchart TD

    A["Circuito existente"]
    --> B["Ecuaciones de entrada"]

    B --> C["Ecuaciones características"]

    C --> D["Estados siguientes"]

    D --> E["Tabla de estados"]

    E --> F["Diagrama de estados"]

    F --> G["Interpretar funcionamiento"]
```

## Ejemplo de análisis

Se tiene un flip-flop D cuya entrada está definida por:

$$D=Q\oplus X$$

Como la ecuación característica del flip-flop D es:

$$Q^{+}=D$$

Se obtiene:

$$Q^{+}=Q\oplus X$$

### Tabla de estados

| Q presente | X | Q siguiente |
|:---:|:---:|:---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Interpretación

- Cuando X=0, el estado se mantiene.
- Cuando X=1, el estado conmuta.

El circuito reproduce el comportamiento de un flip-flop T.

---

<a id="diseno"></a>

# 8. Procedimiento de diseño secuencial

Diseñar un circuito secuencial consiste en transformar
una especificación de comportamiento en un circuito digital.

```mermaid
flowchart TD

    A["1. Definir el problema"]

    A --> B["2. Identificar entradas y salidas"]

    B --> C["3. Determinar estados"]

    C --> D["4. Dibujar el diagrama"]

    D --> E["5. Construir tabla de estados"]

    E --> F["6. Asignar códigos binarios"]

    F --> G["7. Seleccionar flip-flops"]

    G --> H["8. Construir tabla de excitación"]

    H --> I["9. Simplificar con Karnaugh"]

    I --> J["10. Implementar"]

    J --> K["11. Simular y verificar"]
```

El objetivo es obtener una implementación lógica que
cumpla con el comportamiento requerido.

---

<a id="detector"></a>

# 9. Ejemplo resuelto: detector de secuencia 101

## 9.1. Enunciado

Diseñar un circuito secuencial síncrono capaz de detectar
la secuencia binaria:

```text
101
```

El circuito debe generar una salida Z=1 cada vez
que reconoce la secuencia.

Se utilizará una máquina de estados Mealy con solapamiento.

El solapamiento permite que el último bit de una secuencia
detectada pueda utilizarse como el primer bit de otra.

Por ejemplo:

```text
Entrada:  1 0 1 0 1
Salida:   0 0 1 0 1
```

Se producen dos detecciones.

---

## 9.2. Identificación de entradas y salidas

| Variable | Descripción |
|---|---|
| X | Bit de entrada |
| Z | Indicador de detección |
| CLK | Reloj |
| RESET | Inicialización del sistema |

---

## 9.3. Determinación de estados

| Estado | Significado |
|:---:|---|
| S0 | No se ha reconocido un prefijo de la secuencia |
| S1 | Se ha reconocido el primer bit 1 |
| S2 | Se ha reconocido la secuencia parcial 10 |

El estado inicial será S0.

---

## 9.4. Diagrama de estados

<p align="center">
  <img src="../assets/detector-101.svg"
       width="100%"
       alt="Diagrama de estados del detector Mealy 101">
</p>

### Interpretación

Desde S0:

- Si X=0, permanece en S0.
- Si X=1, pasa a S1.

Desde S1:

- Si X=0, pasa a S2.
- Si X=1, permanece en S1.

Desde S2:

- Si X=0, regresa a S0.
- Si X=1, detecta 101, genera Z=1 y regresa a S1.

El regreso a S1 después de una detección permite el solapamiento.

---

## 9.5. Tabla de estados

| Estado actual | X=0: Estado siguiente | Z | X=1: Estado siguiente | Z |
|:---:|:---:|:---:|:---:|:---:|
| S0 | S0 | 0 | S1 | 0 |
| S1 | S2 | 0 | S1 | 0 |
| S2 | S0 | 0 | S1 | 1 |

---

## 9.6. Asignación binaria

Se necesitan tres estados.

$$n=\lceil\log_2(3)\rceil=2$$

Por tanto, se utilizarán dos flip-flops.

| Estado | Q1 | Q0 |
|:---:|:---:|:---:|
| S0 | 0 | 0 |
| S1 | 0 | 1 |
| S2 | 1 | 0 |
| Sin utilizar | 1 | 1 |

El estado 11 será tratado como un estado no utilizado
que debe regresar a S0 en el siguiente flanco.

---

## 9.7. Selección de flip-flops

Se utilizarán dos flip-flops D.

Su ecuación característica es:

$$Q^{+}=D$$

En consecuencia:

$$D_1=Q_1^{+}$$

$$D_0=Q_0^{+}$$

Esta elección facilita la obtención de las funciones
del estado siguiente.

---

## 9.8. Tabla de estados y excitaciones

| Q1 | Q0 | X | Q1⁺ | Q0⁺ | D1 | D0 | Z |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 |

---

## 9.9. Simplificación mediante mapas de Karnaugh

Para obtener las ecuaciones se emplean las variables:

```text
Q1, Q0, X
```

Las filas se organizan utilizando código Gray.

### Mapa de Karnaugh para D1

| Q1Q0 \ X | 0 | 1 |
|:---:|:---:|:---:|
| 00 | 0 | 0 |
| 01 | **1** | 0 |
| 11 | 0 | 0 |
| 10 | 0 | 0 |

Solo existe un minitérmino activo.

$$D_1=\overline{Q_1}Q_0\overline{X}$$

---

### Mapa de Karnaugh para D0

| Q1Q0 \ X | 0 | 1 |
|:---:|:---:|:---:|
| 00 | 0 | **1** |
| 01 | 0 | **1** |
| 11 | 0 | 0 |
| 10 | 0 | **1** |

Se forman dos agrupaciones.

Grupo 1:

```text
Filas 00 y 01, columna X=1
```

$$\overline{Q_1}X$$

Grupo 2:

```text
Filas 00 y 10, columna X=1
```

Estas filas son adyacentes por los extremos del mapa.

$$\overline{Q_0}X$$

La expresión simplificada es:

$$D_0=\overline{Q_1}X+\overline{Q_0}X$$

Factorizando:

$$D_0=X(\overline{Q_1}+\overline{Q_0})$$

Aplicando la ley de De Morgan:

$$D_0=X\overline{Q_1Q_0}$$

---

### Mapa de Karnaugh para Z

| Q1Q0 \ X | 0 | 1 |
|:---:|:---:|:---:|
| 00 | 0 | 0 |
| 01 | 0 | 0 |
| 11 | 0 | 0 |
| 10 | 0 | **1** |

La salida se activa únicamente cuando el estado presente
es S2=10 y la entrada X=1.

$$Z=Q_1\overline{Q_0}X$$

---

## 9.10. Ecuaciones finales

| Señal | Función |
|---|---|
| D1 | Q1'·Q0·X' |
| D0 | X·(Q1'+Q0') |
| Z | Q1·Q0'·X |

Estas ecuaciones permiten implementar el detector
mediante compuertas lógicas y flip-flops D.

---

<a id="implementacion"></a>

# 10. Implementación mediante compuertas

<p align="center">
  <img src="../assets/detector-101-circuito.svg"
       width="100%"
       alt="Implementación lógica del detector de secuencia 101">
</p>

## 10.1. Componentes lógicos

Para la implementación pueden utilizarse:

- dos flip-flops D;
- una compuerta NOT para X;
- inversores para las señales de estado, si son necesarios;
- dos compuertas AND de tres entradas;
- una compuerta NAND de dos entradas;
- una compuerta AND de dos entradas;
- una señal de reloj común;
- una señal de inicialización.

Si los flip-flops proporcionan las salidas complementarias Q',
pueden utilizarse directamente sin añadir inversores
para las variables de estado.

## 10.2. Función D1

$$D_1=\overline{Q_1}Q_0\overline{X}$$

Se utiliza una compuerta AND de tres entradas.

## 10.3. Función D0

$$D_0=X\overline{Q_1Q_0}$$

Se utiliza una compuerta NAND para Q1 y Q0,
seguida de una compuerta AND con la entrada X.

## 10.4. Función de salida

$$Z=Q_1\overline{Q_0}X$$

Se obtiene mediante una compuerta AND de tres entradas.

## 10.5. Inicialización

La señal de reset debe establecer:

```text
Q1 = 0

Q0 = 0
```

De esta manera, el detector comienza en el estado S0.

Los dos flip-flops utilizan el mismo reloj.

---

<a id="verificacion"></a>

# 11. Verificación del funcionamiento

Se prueba el detector con la secuencia:

```text
10101
```

Estado inicial:

```text
S0 = 00
```

| Paso | X | Estado presente | Estado siguiente | Z |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | S0 | S1 | 0 |
| 2 | 0 | S1 | S2 | 0 |
| 3 | 1 | S2 | S1 | 1 |
| 4 | 0 | S1 | S2 | 0 |
| 5 | 1 | S2 | S1 | 1 |

## Resultado

```text
Entrada:  1 0 1 0 1

Salida:   0 0 1 0 1
```

La salida Z=1 se genera en las dos transiciones
que completan la secuencia 101.

## Representación del solapamiento

```text
Entrada:  1 0 1 0 1
          └───┘
              └───┘
```

El tercer bit pertenece a las dos secuencias detectadas.

La prueba demuestra el comportamiento esperado del diseño
en el modelo lógico ideal.

---

<a id="alternativa"></a>

# 12. Detector 101 mediante modelo Moore

La misma secuencia puede detectarse utilizando
una máquina de estados Moore.

En este caso se requiere un estado adicional para
representar la detección completa.

| Estado | Significado | Z |
|:---:|---|:---:|
| S0 | No se reconoce un prefijo | 0 |
| S1 | Se reconoce 1 | 0 |
| S2 | Se reconoce 10 | 0 |
| S3 | Se reconoce 101 | 1 |

## Diagrama de estados

```mermaid
stateDiagram-v2

    [*] --> S0

    state "S0 / Z=0" as S0
    state "S1 / Z=0" as S1
    state "S2 / Z=0" as S2
    state "S3 / Z=1" as S3

    S0 --> S0: 0
    S0 --> S1: 1

    S1 --> S2: 0
    S1 --> S1: 1

    S2 --> S0: 0
    S2 --> S3: 1

    S3 --> S2: 0
    S3 --> S1: 1
```

## Tabla de estados

| Estado actual | X=0 | X=1 | Z |
|:---:|:---:|:---:|:---:|
| S0 | S0 | S1 | 0 |
| S1 | S2 | S1 | 0 |
| S2 | S0 | S3 | 0 |
| S3 | S2 | S1 | 1 |

La salida se activa cuando el sistema alcanza S3.

## Comparación de ambos detectores

| Característica | Moore | Mealy |
|---|:---:|:---:|
| Estados utilizados | 4 | 3 |
| Flip-flops mínimos | 2 | 2 |
| Salida depende de | Estado | Estado y entrada |
| Solapamiento | Sí | Sí |

Aunque Mealy utiliza menos estados en este ejemplo,
ambos modelos necesitan dos flip-flops con codificación binaria.

---

<a id="aplicaciones"></a>

# 13. Aplicaciones de los circuitos secuenciales

Las máquinas de estados finitos se utilizan para diseñar
sistemas que deben reaccionar ante eventos y secuencias.

```mermaid
flowchart TD

    A["Máquinas de estados finitos"]

    A --> B["Semáforos"]

    A --> C["Sistemas de acceso"]

    A --> D["Unidades de control"]

    A --> E["Detectores de secuencia"]

    A --> F["Protocolos de comunicación"]

    A --> G["Sistemas embebidos"]
```

## Ejemplos de aplicación

- control de semáforos;
- sistemas de seguridad digital;
- reconocimiento de secuencias binarias;
- control de procesos automatizados;
- funcionamiento de máquinas expendedoras;
- controladores de procesadores;
- sistemas de comunicación.

---

<a id="resumen"></a>

# 14. Resumen y conclusión

## Conceptos esenciales

| Concepto | Idea principal |
|---|---|
| Estado | Información almacenada en el sistema |
| Transición | Cambio entre estados |
| FSM | Máquina con un conjunto finito de estados |
| Moore | Salida dependiente del estado |
| Mealy | Salida dependiente del estado y la entrada |
| Tabla de estados | Representa las transiciones |
| Tabla de excitación | Determina las entradas de los flip-flops |
| Karnaugh | Simplifica las funciones lógicas |
| Detector de secuencia | Reconoce un patrón de bits |
| Solapamiento | Permite compartir bits entre detecciones |

## Fórmulas fundamentales

Estado siguiente:

$$Q^{+}=f(Q,X)$$

Salida Moore:

$$Z=g(Q)$$

Salida Mealy:

$$Z=g(Q,X)$$

Flip-flop D:

$$Q^{+}=D$$

Número mínimo de flip-flops con codificación binaria:

$$n=\lceil\log_2(N)\rceil$$

## Relación con los conocimientos anteriores

```mermaid
flowchart TD

    A["Álgebra de Boole"]

    A --> B["Mapas de Karnaugh"]

    B --> C["Compuertas lógicas"]

    C --> D["Latches"]

    D --> E["Flip-flops"]

    E --> F["Máquinas de estados"]

    F --> G["Diseño secuencial"]
```

## Conclusión

El análisis y diseño de circuitos secuenciales permite integrar
los conocimientos fundamentales de la electrónica digital.

Las máquinas de estados Moore y Mealy proporcionan herramientas
para representar sistemas cuyo funcionamiento depende de
los estados almacenados.

Mediante diagramas de estados, tablas de excitación y mapas
de Karnaugh es posible transformar una especificación de
comportamiento en un circuito digital funcional.

El detector de secuencia 101 constituye un ejemplo de aplicación
de estos conocimientos y permite comprender la relación entre
la teoría, las expresiones booleanas y la implementación digital.

---

# 📚 Referencias bibliográficas

- Universidad Nacional de Loja. Sílabo de Diseño de Circuitos, semana 9.
- Carpinelli, J. D. (2023). *An Introduction to Digital Logic Design*. [Consultar libro](https://digitalcommons.njit.edu/oat/1/).
- Texas Instruments. [SN74LS74A — Flip-flops D](https://www.ti.com/product/SN74LS74A).
- Texas Instruments. [SN74LS76A — Flip-flops JK](https://www.ti.com/product/SN74LS76A).

---

<div align="center">

**Diseño de Circuitos — Semana 9**

Sdier Emanuel Roblez Roblez

[⬅ Semana 8](../semana-8/README.md) |
[⬆ Volver al contenido](#contenido) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[Resumen de la Unidad ➡](../resumen-unidad/README.md)

</div>
