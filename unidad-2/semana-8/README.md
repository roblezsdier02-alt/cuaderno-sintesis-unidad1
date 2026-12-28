<div align="center">

# 🟠 SEMANA 8

## Flip-flops D, JK y T

**Diseño de Circuitos — Cuaderno Digital de Síntesis**

[🏠 Inicio](../../README.md) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[⬅ Semana 7](../semana-7/README.md)

</div>

---

<a id="contenido"></a>

# 📑 Contenido

1. [Introducción](#introduccion)
2. [Diferencias entre latch y flip-flop](#comparacion)
3. [Flancos de activación](#flancos)
4. [Flip-flop D](#flipflop-d)
5. [Flip-flop JK](#flipflop-jk)
6. [Flip-flop T](#flipflop-t)
7. [Tablas de excitación](#excitacion)
8. [Entradas asíncronas](#asincronas)
9. [Conversión entre flip-flops](#conversion)
10. [Diagramas temporales](#diagramas)
11. [Circuitos integrados](#integrados)
12. [Ejemplos resueltos](#ejemplos)
13. [Aplicaciones](#aplicaciones)
14. [Resumen y conclusión](#resumen)

---

<a id="introduccion"></a>

# 1. Introducción

Los flip-flops son elementos biestables utilizados en los circuitos
digitales para almacenar un bit de información.

Su característica principal es que permiten actualizar el estado
almacenado mediante un flanco activo de la señal de reloj.

Entre los principales tipos de flip-flops se encuentran:

- Flip-flop D.
- Flip-flop JK.
- Flip-flop T.

Estos dispositivos constituyen una base fundamental para el diseño
de registros, contadores, memorias y máquinas de estados finitos.

<p align="center">
  <img src="../assets/flipflops-d-jk-t.svg"
       width="100%"
       alt="Símbolos y ecuaciones de los flip-flops D, JK y T">
</p>

---

<a id="comparacion"></a>

# 2. Diferencias entre latch y flip-flop

Aunque ambos dispositivos permiten almacenar un bit, presentan
diferencias importantes en su funcionamiento.

Un latch responde al nivel activo de su señal de habilitación.

Un flip-flop responde al flanco activo de su señal de reloj.

| Característica | Latch | Flip-flop |
|---|---|---|
| Información almacenada | Un bit | Un bit |
| Activación | Nivel | Flanco |
| Señal de control | Enable | Clock |
| Actualización | Durante la habilitación | En el flanco activo |
| Aplicación | Almacenamiento sensible a nivel | Sistemas secuenciales síncronos |

<p align="center">
  <img src="../assets/latch-flipflop-tiempo.svg"
       width="100%"
       alt="Comparación temporal entre latch D y flip-flop D">
</p>

En el diagrama se observa que el latch puede modificar su salida
mientras la habilitación permanece activa.

En cambio, el flip-flop únicamente captura información durante
el flanco correspondiente, suponiendo que sus entradas asíncronas
se encuentran inactivas.

---

<a id="flancos"></a>

# 3. Flancos de activación

Una señal de reloj presenta transiciones entre niveles lógicos.

## 3.1. Flanco ascendente

Representa la transición de un nivel lógico bajo hacia uno alto.

```text
0 → 1
```

Se conoce también como:

```text
Rising Edge
```

## 3.2. Flanco descendente

Representa la transición de un nivel lógico alto hacia uno bajo.

```text
1 → 0
```

Se conoce también como:

```text
Falling Edge
```

## 3.3. Simbología

El triángulo ubicado en la entrada CLK de un flip-flop indica
sensibilidad al flanco.

Si aparece una burbuja junto al indicador de reloj, normalmente
representa activación por flanco descendente.

El flanco activo debe verificarse en la hoja de datos
del circuito integrado utilizado.

---

<a id="flipflop-d"></a>

# 4. Flip-flop D

El flip-flop D almacena el valor presente en su entrada de datos
cuando ocurre el flanco activo de reloj.

Su nombre proviene de Data.

## 4.1. Entradas y salidas

| Identificador | Significado |
|---|---|
| D | Entrada de datos |
| CLK | Señal de reloj |
| Q | Estado almacenado |
| Q' | Estado complementario |

## 4.2. Tabla característica

| D | Q siguiente |
|:---:|:---:|
| 0 | 0 |
| 1 | 1 |

## 4.3. Ecuación característica

$$Q^{+}=D$$

Esto significa que el estado siguiente corresponde al dato
capturado durante el flanco activo.

## 4.4. Ejemplo de funcionamiento

Si antes de un flanco ascendente se tiene:

```text
D = 1

Q anterior = 0
```

Después del flanco, considerando el retardo de propagación:

```text
Q siguiente = 1
```

Si posteriormente D cambia a 0, pero no ocurre otro flanco activo,
la salida Q conserva su valor almacenado.

## 4.5. Aplicaciones

- almacenamiento de información;
- registros digitales;
- registros de desplazamiento;
- sincronización de datos;
- máquinas de estados.

---

<a id="flipflop-jk"></a>

# 5. Flip-flop JK

El flip-flop JK es un elemento de memoria que incorpora dos entradas
de control.

Permite conservar, establecer, restablecer o conmutar su estado.

## 5.1. Entradas

```text
J = Entrada de control

K = Entrada de control

CLK = Reloj
```

## 5.2. Tabla característica

| J | K | Q siguiente | Operación |
|:---:|:---:|:---:|---|
| 0 | 0 | Q | Mantener |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Q' | Conmutar |

## 5.3. Ecuación característica

$$Q^{+}=J\overline{Q}+\overline{K}Q$$

## 5.4. Operación de mantenimiento

Cuando:

```text
J = 0

K = 0
```

El flip-flop conserva su estado anterior.

## 5.5. Operación Reset

Cuando:

```text
J = 0

K = 1
```

En el flanco activo:

```text
Q siguiente = 0
```

## 5.6. Operación Set

Cuando:

```text
J = 1

K = 0
```

En el flanco activo:

```text
Q siguiente = 1
```

## 5.7. Operación Toggle

Cuando:

```text
J = 1

K = 1
```

El flip-flop conmuta su estado.

```text
Si Q = 0, entonces Q siguiente = 1.

Si Q = 1, entonces Q siguiente = 0.
```

Esta operación diferencia al flip-flop JK del latch SR convencional,
ya que la combinación 11 representa una operación válida de conmutación.

## 5.8. Aplicaciones

- contadores binarios;
- divisores de frecuencia;
- sistemas de control;
- circuitos secuenciales.

---

<a id="flipflop-t"></a>

# 6. Flip-flop T

El flip-flop T recibe su nombre de Toggle.

Su funcionamiento consiste en mantener o invertir el estado almacenado
dependiendo del valor de su entrada T.

## 6.1. Tabla característica

| T | Q siguiente | Operación |
|:---:|:---:|---|
| 0 | Q | Mantener |
| 1 | Q' | Conmutar |

## 6.2. Ecuación característica

$$Q^{+}=T\oplus Q$$

También puede expresarse como:

$$Q^{+}=\overline{T}Q+T\overline{Q}$$

## 6.3. Funcionamiento

Cuando T=0:

```text
Q siguiente = Q anterior
```

Cuando T=1:

```text
Q siguiente = complemento de Q anterior
```

## 6.4. División de frecuencia

Si se mantiene T=1, el flip-flop cambia de estado
en cada flanco activo.

| Flanco | Estado Q |
|:---:|:---:|
| Inicial | 0 |
| 1 | 1 |
| 2 | 0 |
| 3 | 1 |
| 4 | 0 |

Por cada dos periodos del reloj se completa un periodo
de la señal de salida.

$$f_Q=\frac{f_{CLK}}{2}$$

Esta propiedad permite utilizar el flip-flop T
como divisor de frecuencia.

---

<a id="excitacion"></a>

# 7. Tablas de excitación

Las tablas de excitación permiten determinar los valores de entrada
necesarios para obtener una transición específica.

Se utilizan principalmente durante el diseño de circuitos
secuenciales.

## Diferencia fundamental

| Tabla característica | Tabla de excitación |
|---|---|
| Determina el próximo estado | Determina las entradas necesarias |
| Se conocen las entradas | Se conoce la transición deseada |
| Se utiliza para analizar | Se utiliza para diseñar |

## 7.1. Tabla general de excitación

| Q presente | Q siguiente | D | J | K | T |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | X | 0 |
| 0 | 1 | 1 | 1 | X | 1 |
| 1 | 0 | 0 | X | 1 | 1 |
| 1 | 1 | 1 | X | 0 | 0 |

La letra X representa una condición indiferente, es decir,
puede tomar el valor 0 o 1.

## 7.2. Ejemplo de transición

Se desea cambiar el estado:

```text
Q = 1 → Q siguiente = 0
```

Las entradas necesarias son:

| Flip-flop | Entrada requerida |
|---|---|
| D | D=0 |
| JK | J=X, K=1 |
| T | T=1 |

## 7.3. Importancia en el diseño secuencial

```mermaid
flowchart TD

    A["Estado presente"] --> B["Estado siguiente deseado"]

    B --> C["Tabla de excitación"]

    C --> D["Determinar entradas"]

    D --> E["Simplificar funciones lógicas"]

    E --> F["Implementar el circuito"]
```

---

<a id="asincronas"></a>

# 8. Entradas asíncronas

Algunos flip-flops incorporan entradas adicionales que permiten
modificar su estado sin esperar un flanco de reloj.

Las más comunes son:

```text
PRE = Preset

CLR = Clear
```

## 8.1. Preset

Permite establecer directamente:

```text
Q = 1
```

## 8.2. Clear

Permite establecer directamente:

```text
Q = 0
```

## 8.3. Entradas activas en bajo

En dispositivos como el SN74LS74A, las entradas PRE y CLR
son activas en bajo.

| PRE' | CLR' | Q | Operación |
|:---:|:---:|:---:|---|
| 1 | 1 | Según reloj y dato | Normal |
| 0 | 1 | 1 | Preset |
| 1 | 0 | 0 | Clear |
| 0 | 0 | No válido para operación normal | Condición especial |

La activación simultánea de ambas entradas hace que las
salidas de este dispositivo dejen de ser complementarias.

Debe evitarse esta combinación durante el funcionamiento normal.

Las entradas asíncronas permiten inicializar circuitos
secuenciales antes de comenzar su operación.

---

<a id="conversion"></a>

# 9. Conversión entre flip-flops

Es posible obtener el comportamiento de un tipo de flip-flop
utilizando otro tipo y añadiendo lógica combinacional.

## 9.1. Conversión de JK a T

Se conectan las entradas J y K a una única señal T.

```text
J = K = T
```

```mermaid
flowchart LR

    T["Entrada T"] --> J["Entrada J"]

    T --> K["Entrada K"]

    J --> F["Flip-flop JK"]

    K --> F

    F --> Q["Salida Q"]
```

Cuando T=0, el estado se conserva.

Cuando T=1, el estado conmuta.

## 9.2. Conversión de D a T

Para obtener el comportamiento de un flip-flop T
utilizando un flip-flop D:

$$D=T\oplus Q$$

Se requiere una compuerta XOR y realimentación
desde la salida Q.

```mermaid
flowchart LR

    T["Entrada T"] --> X["XOR"]

    X --> F["Flip-flop D"]

    F --> Q["Salida Q"]

    Q --> X
```

## 9.3. Conversión de D a JK

Para reproducir el comportamiento JK utilizando
un flip-flop D:

$$D=J\overline{Q}+\overline{K}Q$$

## 9.4. Conversión de JK a D

Para reproducir el comportamiento D utilizando un flip-flop JK:

$$J=D$$

$$K=\overline{D}$$

## 9.5. Tabla de conversiones

| Flip-flop disponible | Comportamiento deseado | Conexión |
|---|---|---|
| JK | T | J=K=T |
| D | T | D=T⊕Q |
| D | JK | D=JQ'+K'Q |
| JK | D | J=D, K=D' |

---

<a id="diagramas"></a>

# 10. Diagramas temporales

Los diagramas temporales representan la evolución de las señales
digitales a través del tiempo.

Permiten observar:

- cambios en las entradas;
- flancos de reloj;
- estados presentes;
- estados siguientes;
- momentos de captura de información.

<p align="center">
  <img src="../assets/flipflops-diagrama-temporal.svg"
       width="100%"
       alt="Diagramas temporales de flip-flops D, JK y T">
</p>

## Interpretación

En el ejemplo se consideran cinco flancos ascendentes y
un estado inicial Q=0 para cada flip-flop.

| Flanco | D | J | K | T | Q(D) | Q(JK) | Q(T) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 1 | 0 | 1 | 1 | 1 | 1 |
| 2 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 3 | 1 | 1 | 1 | 1 | 1 | 0 | 1 |
| 4 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 5 | 0 | 0 | 1 | 1 | 0 | 0 | 1 |

Entre flancos activos, las salidas permanecen almacenadas.

El diagrama supone que los datos cumplen los tiempos
de establecimiento y mantenimiento, y omite los retardos
de propagación para facilitar su interpretación.

---

<a id="integrados"></a>

# 11. Circuitos integrados

## 11.1. SN74LS74A

Es un circuito integrado que contiene dos flip-flops D.

Características principales:

- disparo por flanco ascendente;
- salidas Q y Q';
- entradas asíncronas Preset y Clear;
- entradas asíncronas activas en bajo.

Puede utilizarse para implementar registros y circuitos
de almacenamiento digital.

[Consultar hoja de datos del SN74LS74A](https://www.ti.com/product/SN74LS74A)

## 11.2. SN74LS76A

Es un circuito integrado que contiene dos flip-flops JK.

Características principales:

- disparo por flanco descendente;
- entradas J y K;
- salidas complementarias;
- entradas asíncronas de Preset y Clear.

Puede utilizarse para construir contadores y circuitos
de conmutación.

[Consultar hoja de datos del SN74LS76A](https://www.ti.com/product/SN74LS76A)

> La polaridad de las señales y la distribución física de pines
> deben verificarse en la hoja de datos del modelo exacto.

---

<a id="ejemplos"></a>

# 12. Ejemplos resueltos

## Ejemplo 1. Análisis de un flip-flop D

Se tiene un flip-flop D con estado inicial Q=0.

En cinco flancos activos se aplican los datos:

```text
D = 1, 0, 1, 1, 0
```

| Flanco | Entrada D | Q anterior | Q siguiente |
|:---:|:---:|:---:|:---:|
| 1 | 1 | 0 | 1 |
| 2 | 0 | 1 | 0 |
| 3 | 1 | 0 | 1 |
| 4 | 1 | 1 | 1 |
| 5 | 0 | 1 | 0 |

### Resultado

```text
Q = 1, 0, 1, 1, 0
```

---

## Ejemplo 2. Análisis de un flip-flop JK

Se tiene un estado inicial Q=0.

| Flanco | J | K | Q anterior | Q siguiente | Operación |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 1 | 0 | 0 | 1 | Set |
| 2 | 0 | 0 | 1 | 1 | Mantener |
| 3 | 1 | 1 | 1 | 0 | Toggle |
| 4 | 1 | 1 | 0 | 1 | Toggle |
| 5 | 0 | 1 | 1 | 0 | Reset |

### Resultado

```text
Q = 1, 1, 0, 1, 0
```

---

## Ejemplo 3. Divisor de frecuencia

Se aplica una señal de reloj de 1000 Hz a un flip-flop T
con entrada T=1.

Calcular la frecuencia de salida.

### Fórmula

$$f_Q=\frac{f_{CLK}}{2}$$

### Sustitución

$$f_Q=\frac{1000}{2}$$

### Resultado

$$f_Q=500\;Hz$$

El flip-flop divide la frecuencia de entrada entre dos.

---

## Ejemplo 4. Determinación de entradas de excitación

Se desea realizar la transición:

```text
Q presente = 0

Q siguiente = 1
```

Consultando la tabla de excitación:

| Tipo de flip-flop | Entrada necesaria |
|---|---|
| D | D=1 |
| JK | J=1, K=X |
| T | T=1 |

Los tres dispositivos pueden producir la transición deseada
mediante diferentes señales de entrada.

---

<a id="aplicaciones"></a>

# 13. Aplicaciones de los flip-flops

```mermaid
flowchart TD

    A["Flip-flops"]

    A --> B["Registros"]

    A --> C["Contadores"]

    A --> D["Divisores de frecuencia"]

    A --> E["Máquinas de estados"]

    A --> F["Almacenamiento digital"]
```

Los flip-flops permiten construir sistemas digitales capaces
de almacenar información y actualizarla de manera sincronizada.

Su utilización es fundamental en computadoras, sistemas
embebidos y circuitos electrónicos digitales.

---

<a id="resumen"></a>

# 14. Resumen y conclusión

## Tabla comparativa

| Flip-flop | Entradas | Ecuación característica | Función principal |
|:---:|---|---|---|
| D | D | Q⁺=D | Almacenar datos |
| JK | J, K | Q⁺=JQ'+K'Q | Mantener, establecer, borrar o conmutar |
| T | T | Q⁺=T⊕Q | Mantener o conmutar |

## Conceptos fundamentales

- Los flip-flops almacenan un bit.
- Su actualización normal ocurre en un flanco activo.
- Las tablas características permiten analizar su comportamiento.
- Las tablas de excitación permiten diseñar transiciones.
- Las entradas asíncronas permiten inicializar estados.
- El flip-flop T puede utilizarse para dividir frecuencias.
- Los flip-flops son fundamentales para construir circuitos secuenciales.

## Conclusión

Los flip-flops D, JK y T permiten comprender cómo un sistema digital
almacena información y modifica su estado de manera sincronizada.

El estudio de sus ecuaciones características, tablas de excitación
y diagramas temporales facilita el análisis y diseño de circuitos
secuenciales.

Estos conocimientos serán utilizados en la siguiente semana
para desarrollar máquinas de estados finitos y detectores de secuencia.

---

# 📚 Referencias bibliográficas

- Universidad Nacional de Loja. Sílabo de Diseño de Circuitos, semana 8.
- Carpinelli, J. D. (2023). *An Introduction to Digital Logic Design*. [Consultar libro](https://digitalcommons.njit.edu/oat/1/).
- Texas Instruments. [SN74LS74A — Dual D-Type Positive-Edge-Triggered Flip-Flops](https://www.ti.com/product/SN74LS74A).
- Texas Instruments. [SN74LS76A — Dual JK Flip-Flops](https://www.ti.com/product/SN74LS76A).

---

<div align="center">

**Diseño de Circuitos — Semana 8**

Sdier Emanuel Roblez Roblez

[⬅ Semana 7](../semana-7/README.md) |
[⬆ Volver al contenido](#contenido) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[Semana 9 ➡](../semana-9/README.md)

</div>
