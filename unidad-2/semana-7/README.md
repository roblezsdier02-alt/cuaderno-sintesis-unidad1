<div align="center">

# 🔵 SEMANA 7

## Introducción a los circuitos secuenciales y latches

**Diseño de Circuitos — Cuaderno Digital de Síntesis**

[🏠 Inicio](../../README.md) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[⬅ Semana 5](../semana-5/README.md)

</div>

---

<a id="contenido"></a>

# 📑 Contenido

1. [Introducción](#introduccion)
2. [Circuitos combinacionales y secuenciales](#comparacion)
3. [Realimentación y memoria](#realimentacion)
4. [Latch SR con NOR](#latch-nor)
5. [Latch SR con NAND](#latch-nand)
6. [Latch D](#latch-d)
7. [Señal de reloj](#reloj)
8. [Parámetros temporales](#temporizacion)
9. [Temporizador NE555](#ne555)
10. [Ejemplos resueltos](#ejemplos)
11. [Resumen](#resumen)
12. [Conclusión](#conclusion)

---

<a id="introduccion"></a>

# 1. Introducción

Los circuitos secuenciales son sistemas digitales capaces de almacenar
información y conservar estados anteriores.

A diferencia de los circuitos combinacionales, su comportamiento no depende
únicamente de las entradas actuales, sino también de la información almacenada.

Esta característica permite implementar sistemas digitales como:

- memorias;
- registros;
- contadores;
- sistemas de control;
- procesadores;
- máquinas de estados finitos.

Los latches constituyen uno de los elementos fundamentales para comprender
el almacenamiento de información digital.

---

<a id="comparacion"></a>

# 2. Circuitos combinacionales y secuenciales

<p align="center">
  <img src="../assets/combinacional-secuencial.svg"
       width="100%"
       alt="Comparación entre circuitos combinacionales y secuenciales">
</p>

## 2.1. Circuitos combinacionales

La salida depende exclusivamente de las entradas actuales.

```text
Y = f(X)
```

Donde:

- X representa las entradas.
- Y representa las salidas.

Ejemplos:

- sumadores;
- multiplexores;
- decodificadores;
- comparadores.

## 2.2. Circuitos secuenciales

El estado siguiente depende de las entradas actuales y del estado presente.

```text
Q siguiente = f(X, Q presente)
```

Donde:

- X representa las entradas.
- Q representa el estado almacenado.
- Q siguiente representa el próximo estado del circuito.

## 2.3. Tabla comparativa

| Característica | Combinacional | Secuencial |
|---|---|---|
| Memoria | No conserva estados | Conserva estados |
| Comportamiento | Entradas actuales | Entradas y estado presente |
| Realimentación | No necesaria | Permite conservar o utilizar el estado |
| Reloj | No necesario | Se utiliza en sistemas síncronos |
| Ejemplo | Sumador | Flip-flop |

---

<a id="realimentacion"></a>

# 3. Realimentación y memoria

La realimentación consiste en utilizar una señal de salida como parte
de las entradas del circuito.

Esta propiedad permite que un sistema conserve información incluso
después de retirar la señal que estableció su estado.

```mermaid
flowchart LR

    A["Entradas"] --> B["Lógica combinacional"]

    B --> C["Elemento de memoria"]

    C --> B

    B --> D["Salida"]
```

Un elemento capaz de mantener dos estados estables se denomina
elemento biestable.

Los dos estados pueden representar:

```text
Q = 0

Q = 1
```

Por tanto, un latch puede almacenar un bit de información.

---

<a id="latch-nor"></a>

# 4. Latch SR con compuertas NOR

El latch SR es un circuito biestable que permite establecer,
restablecer y conservar información.

SR significa:

- S: Set, establecimiento.
- R: Reset, restablecimiento.

Presenta normalmente dos salidas:

```text
Q

Q'
```

En los estados válidos, Q' es el complemento de Q.

<p align="center">
  <img src="../assets/latch-sr.svg"
       width="100%"
       alt="Latch SR con realimentación">
</p>

## 4.1. Tabla de funcionamiento

| S | R | Q siguiente | Operación |
|:---:|:---:|:---:|---|
| 0 | 0 | Q anterior | Mantener |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | No válido | Estado prohibido |

## 4.2. Estado de memoria

Cuando:

```text
S = 0

R = 0
```

El circuito conserva su estado anterior.

## 4.3. Estado Set

Cuando:

```text
S = 1

R = 0
```

Se obtiene:

```text
Q = 1

Q' = 0
```

## 4.4. Estado Reset

Cuando:

```text
S = 0

R = 1
```

Se obtiene:

```text
Q = 0

Q' = 1
```

## 4.5. Estado prohibido

Cuando ambas entradas son iguales a 1:

```text
S = 1

R = 1
```

Las dos salidas de las compuertas NOR toman el valor 0.

Esta condición no se utiliza durante la operación normal porque
Q y Q' dejan de ser complementarias.

Si las dos entradas regresan simultáneamente a 0, el estado final
puede resultar impredecible.

## 4.6. Ecuación característica

Para combinaciones de entradas válidas:

$$Q^{+}=S+\overline{R}Q$$

Donde:

- Q representa el estado presente.
- Q⁺ representa el estado siguiente.

---

<a id="latch-nand"></a>

# 5. Latch SR con compuertas NAND

También es posible construir un latch mediante dos compuertas NAND
conectadas por realimentación.

A diferencia del latch NOR, sus entradas son activas en bajo.

Se representan como:

```text
S' = Set activo en bajo

R' = Reset activo en bajo
```

## 5.1. Tabla de funcionamiento

| S' | R' | Q siguiente | Operación |
|:---:|:---:|:---:|---|
| 1 | 1 | Q anterior | Mantener |
| 0 | 1 | 1 | Set |
| 1 | 0 | 0 | Reset |
| 0 | 0 | No válido | Estado prohibido |

## 5.2. Comparación NOR y NAND

| Operación | Latch NOR (S,R) | Latch NAND (S',R') |
|---|:---:|:---:|
| Mantener | 00 | 11 |
| Set | 10 | 01 |
| Reset | 01 | 10 |
| Estado prohibido | 11 | 00 |

En el latch NAND, la combinación prohibida produce inicialmente
dos salidas iguales a 1.

La principal diferencia entre ambos circuitos es la polaridad
de sus entradas.

---

<a id="latch-d"></a>

# 6. Latch D

El latch D es un elemento de memoria que incorpora una entrada
de datos y una señal de habilitación.

Sus entradas principales son:

```text
D = Dato

EN = Habilitación
```

## 6.1. Funcionamiento

En un latch D activo en alto:

- Cuando EN=1, la salida sigue el valor de D.
- Cuando EN=0, la salida conserva el último valor almacenado.

## 6.2. Tabla de funcionamiento

| EN | D | Q siguiente |
|:---:|:---:|:---:|
| 0 | X | Q anterior |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

X representa un valor indiferente.

## 6.3. Ecuación característica

$$Q^{+}=EN\cdot D+\overline{EN}\cdot Q$$

## 6.4. Construcción mediante latch SR

El latch D puede construirse utilizando un latch SR NOR y
compuertas adicionales.

Las señales internas se generan mediante:

$$S=EN\cdot D$$

$$R=EN\cdot\overline{D}$$

```mermaid
flowchart LR

    D["Entrada D"] --> A["AND"]

    D --> N["NOT"]

    N --> B["AND"]

    E["Habilitación EN"] --> A
    E --> B

    A -->|S| L["Latch SR NOR"]
    B -->|R| L

    L --> Q["Salida Q"]
```

En el modelo lógico ideal, esta configuración evita que S y R
se activen simultáneamente.

## 6.5. Diferencia entre latch y flip-flop

El latch es sensible al nivel de la señal de habilitación.

El flip-flop es sensible al flanco activo de una señal de reloj.

<p align="center">
  <img src="../assets/latch-flipflop-tiempo.svg"
       width="100%"
       alt="Comparación temporal entre latch D y flip-flop D">
</p>

| Característica | Latch D | Flip-flop D |
|---|---|---|
| Activación | Nivel | Flanco |
| Captura | Durante la habilitación | En el flanco activo |
| Memoria | Un bit | Un bit |
| Aplicación | Almacenamiento sensible a nivel | Almacenamiento síncrono |

---

<a id="reloj"></a>

# 7. Señal de reloj

La señal de reloj, conocida como Clock o CLK, permite sincronizar
los cambios de estado de un sistema secuencial síncrono.

Normalmente se representa mediante una onda rectangular periódica.

<p align="center">
  <img src="../assets/reloj-tiempo.svg"
       width="100%"
       alt="Periodo y tiempos alto y bajo de una señal digital">
</p>

## 7.1. Flanco ascendente

Es la transición de un nivel lógico bajo a uno alto.

```text
0 → 1
```

## 7.2. Flanco descendente

Es la transición de un nivel lógico alto a uno bajo.

```text
1 → 0
```

## 7.3. Periodo

El periodo representa el tiempo requerido para completar un ciclo.

$$T=t_H+t_L$$

Donde:

- tH es el tiempo en nivel alto.
- tL es el tiempo en nivel bajo.

## 7.4. Frecuencia

Representa la cantidad de ciclos por segundo.

$$f=\frac{1}{T}$$

Su unidad es el hercio (Hz).

## 7.5. Ciclo de trabajo

Representa el porcentaje del periodo durante el cual la señal
permanece en nivel alto.

$$D=\frac{t_H}{T}\times100\%$$

Una señal con ciclo de trabajo del 50 % permanece el mismo tiempo
en nivel alto y bajo.

---

<a id="temporizacion"></a>

# 8. Parámetros temporales

Los circuitos digitales reales no cambian de estado instantáneamente.

Existen parámetros temporales que deben respetarse para garantizar
su funcionamiento correcto.

## 8.1. Tiempo de establecimiento (Setup Time)

Es el tiempo mínimo durante el cual el dato debe permanecer estable
antes del flanco activo del reloj.

## 8.2. Tiempo de mantenimiento (Hold Time)

Es el tiempo mínimo durante el cual el dato debe mantenerse estable
después del flanco activo.

## 8.3. Retardo de propagación

Es el tiempo transcurrido entre un cambio válido de entrada
y la respuesta de la salida.

## 8.4. Metaestabilidad

Puede producirse cuando no se respetan los requisitos temporales
del elemento de memoria.

En estas condiciones, la salida puede tardar más de lo esperado
en estabilizarse.

| Parámetro | Significado |
|---|---|
| Setup | Estabilidad antes del flanco |
| Hold | Estabilidad después del flanco |
| Propagation Delay | Retardo de respuesta |
| Metaestabilidad | Condición transitoria de estabilización incierta |

Los valores exactos deben consultarse en las hojas de datos
del componente utilizado.

---

<a id="ne555"></a>

# 9. Temporizador NE555

El temporizador 555 es un circuito integrado utilizado para
generar señales temporizadas y pulsos eléctricos.

Puede funcionar principalmente en los siguientes modos:

- monoestable;
- astable;
- biestable.

## 9.1. Modo astable

En el modo astable, el NE555 genera una señal periódica
sin necesidad de disparos externos repetidos.

Puede utilizarse como generador de reloj para circuitos digitales.

```mermaid
flowchart LR

    A["Resistencias R1 y R2"] --> B["NE555"]

    C["Condensador C"] --> B

    B --> D["Señal periódica"]

    D --> E["Circuito secuencial"]
```

El funcionamiento se basa en la carga y descarga periódica
de un condensador.

## 9.2. Fórmulas del modo astable convencional

Tiempo en nivel alto:

$$t_H\approx0.693(R_1+R_2)C$$

Tiempo en nivel bajo:

$$t_L\approx0.693R_2C$$

Periodo total:

$$T\approx0.693(R_1+2R_2)C$$

Frecuencia:

$$f\approx\frac{1.44}{(R_1+2R_2)C}$$

Ciclo de trabajo:

$$D\approx\frac{R_1+R_2}{R_1+2R_2}\times100\%$$

Estas expresiones corresponden a la configuración astable
convencional del temporizador.

## 9.3. Aplicaciones

- generación de pulsos;
- señales de reloj de baja frecuencia;
- intermitencia de LED;
- temporizadores;
- sincronización de circuitos;
- pruebas de sistemas secuenciales.

---

<a id="ejemplos"></a>

# 10. Ejemplos resueltos

## Ejemplo 1. Análisis de un latch SR NOR

Se tiene un latch cuyo estado inicial es Q=0.

Determinar la salida después de aplicar las siguientes combinaciones.

| Paso | S | R | Q anterior | Q siguiente | Operación |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 1 | 0 | 0 | 1 | Set |
| 2 | 0 | 0 | 1 | 1 | Memoria |
| 3 | 0 | 1 | 1 | 0 | Reset |
| 4 | 0 | 0 | 0 | 0 | Memoria |

### Resultado

```text
Q = 1, 1, 0, 0
```

---

## Ejemplo 2. Cálculo de la frecuencia

Una señal presenta los siguientes tiempos:

```text
tH = 8 ms

tL = 12 ms
```

### Paso 1. Calcular el periodo

$$T=8+12$$

$$T=20\;ms$$

### Paso 2. Convertir a segundos

$$T=0.020\;s$$

### Paso 3. Calcular la frecuencia

$$f=\frac{1}{0.020}$$

$$f=50\;Hz$$

### Paso 4. Calcular el ciclo de trabajo

$$D=\frac{8}{20}\times100$$

$$D=40\%$$

### Resultado

| Magnitud | Resultado |
|---|---|
| Periodo | 20 ms |
| Frecuencia | 50 Hz |
| Ciclo de trabajo | 40 % |

---

## Ejemplo 3. Temporizador NE555

Se desea calcular la frecuencia de un temporizador astable
con los siguientes valores:

```text
R1 = 10 kΩ

R2 = 68 kΩ

C = 10 µF
```

### Paso 1. Tiempo alto

$$t_H=0.693(10000+68000)(10\times10^{-6})$$

$$t_H\approx0.541\;s$$

### Paso 2. Tiempo bajo

$$t_L=0.693(68000)(10\times10^{-6})$$

$$t_L\approx0.471\;s$$

### Paso 3. Periodo

$$T=0.541+0.471$$

$$T\approx1.012\;s$$

### Paso 4. Frecuencia

$$f=\frac{1}{1.012}$$

$$f\approx0.99\;Hz$$

### Paso 5. Ciclo de trabajo

$$D=\frac{0.541}{1.012}\times100$$

$$D\approx53.4\%$$

### Resultado

| Magnitud | Resultado aproximado |
|---|---|
| Tiempo alto | 0.541 s |
| Tiempo bajo | 0.471 s |
| Periodo | 1.012 s |
| Frecuencia | 0.99 Hz |
| Ciclo de trabajo | 53.4 % |

Los valores reales pueden variar debido a las tolerancias
de los componentes utilizados.

---

<a id="resumen"></a>

# 11. Resumen de la semana

| Concepto | Idea principal |
|---|---|
| Circuito secuencial | Utiliza información de estados anteriores |
| Realimentación | Permite conservar y utilizar un estado |
| Latch SR | Almacena un bit mediante Set y Reset |
| Latch NOR | Entradas activas en alto |
| Latch NAND | Entradas activas en bajo |
| Latch D | Sigue el dato mientras está habilitado |
| Flip-flop | Almacena información en un flanco |
| Reloj | Sincroniza cambios de estado |
| Setup | Estabilidad antes del flanco |
| Hold | Estabilidad después del flanco |
| NE555 | Generador de señales temporizadas |

---

<a id="conclusion"></a>

# 12. Conclusión

Los circuitos secuenciales incorporan la capacidad de almacenar
información mediante elementos de memoria.

Los latches SR y D permiten comprender cómo se conserva un estado
digital a través de la realimentación.

La señal de reloj y los parámetros temporales son fundamentales
para garantizar el funcionamiento adecuado de sistemas síncronos.

Estos conocimientos constituyen la base para estudiar flip-flops,
registros, contadores y máquinas de estados.

---

# 📚 Referencias bibliográficas

- Universidad Nacional de Loja. Material académico de Diseño de Circuitos, semana 7.
- Carpinelli, J. D. (2023). *An Introduction to Digital Logic Design*. [Consultar libro](https://digitalcommons.njit.edu/oat/1/).
- Texas Instruments. [NE555 — Hoja de datos](https://www.ti.com/product/NE555).

---

<div align="center">

**Diseño de Circuitos — Semana 7**

Sdier Emanuel Roblez Roblez

[⬅ Semana 5](../semana-5/README.md) |
[⬆ Volver al contenido](#contenido) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[Semana 8 ➡](../semana-8/README.md)

</div>
