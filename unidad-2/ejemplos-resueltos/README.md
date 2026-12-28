<div align="center">

# 🧩 EJEMPLOS RESUELTOS

## Unidad 2 — Diseño de Circuitos

**Aplicación práctica de los conocimientos estudiados**

[🏠 Inicio](../../README.md) |
[📑 Índice de la Unidad 2](../README.md#indice)

</div>

---

# 🎯 Introducción

Esta sección contiene ejercicios de aplicación relacionados
con las semanas 5, 7, 8 y 9.

Cada ejercicio presenta su procedimiento de resolución
para facilitar la comprensión de los contenidos.

Se recomienda intentar resolver cada problema antes
de desplegar su solución.

---

<a id="contenido"></a>

# 📑 Índice de ejercicios

| Ejercicio | Tema | Acceso |
|:---:|---|:---:|
| 01 | Implementación mediante MUX | [Abrir](#ejercicio1) |
| 02 | Decodificación BCD | [Abrir](#ejercicio2) |
| 03 | Funcionamiento del latch SR | [Abrir](#ejercicio3) |
| 04 | Análisis del latch D | [Abrir](#ejercicio4) |
| 05 | Frecuencia y ciclo de trabajo | [Abrir](#ejercicio5) |
| 06 | Temporizador NE555 | [Abrir](#ejercicio6) |
| 07 | Flip-flop D | [Abrir](#ejercicio7) |
| 08 | Flip-flop JK | [Abrir](#ejercicio8) |
| 09 | Flip-flop T | [Abrir](#ejercicio9) |
| 10 | Tabla de excitación | [Abrir](#ejercicio10) |
| 11 | Detector de secuencia 101 | [Abrir](#ejercicio11) |
| 12 | Análisis de un circuito secuencial | [Abrir](#ejercicio12) |

---

# 🟢 Ejercicios de la Semana 5

<a id="ejercicio1"></a>

## Ejercicio 1. Implementación de una función mediante MUX

Implementar la función:

$$F(A,B,C)=\sum m(0,3,5,7)$$

Utilizando un multiplexor 4:1.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

### Paso 1. Tabla de verdad

| A | B | C | F |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

### Paso 2. Seleccionar A y B

| AB | F(C=0) | F(C=1) | Entrada MUX |
|:---:|:---:|:---:|:---:|
| 00 | 1 | 0 | C' |
| 01 | 0 | 1 | C |
| 10 | 0 | 1 | C |
| 11 | 0 | 1 | C |

### Resultado

```text
I0 = C'

I1 = C

I2 = C

I3 = C
```

La función se implementa utilizando un MUX 4:1
y una inversión de la variable C.

</details>

---

<a id="ejercicio2"></a>

## Ejercicio 2. Decodificación BCD

Determinar el código BCD y los segmentos necesarios
para representar el número 9.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

### Paso 1. Convertir a BCD

```text
9 = 1001
```

### Paso 2. Identificar segmentos

Se deben encender:

```text
a, b, c, d, f, g
```

El segmento e permanece apagado.

### Paso 3. Determinar niveles de salida del 74LS47

Considerando que las salidas son activas en bajo y
el dispositivo se encuentra en funcionamiento normal:

| Segmento | Estado | Nivel de salida |
|:---:|---|:---:|
| a | Encendido | 0 |
| b | Encendido | 0 |
| c | Encendido | 0 |
| d | Encendido | 0 |
| e | Apagado | 1 lógico |
| f | Encendido | 0 |
| g | Encendido | 0 |

### Resultado

El código 1001 permite representar el número 9.

En el 74LS47, el estado alto de una salida de colector abierto
corresponde a su transistor de salida desactivado.

</details>

---

# 🔵 Ejercicios de la Semana 7

<a id="ejercicio3"></a>

## Ejercicio 3. Funcionamiento del latch SR

Se tiene un latch SR NOR cuyo estado inicial es Q=0.

Determinar la secuencia de salida al aplicar:

```text
(S,R) = 10, 00, 01, 00, 10
```

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

<p align="center">
  <img src="../assets/latch-sr.svg"
       width="100%"
       alt="Latch SR">
</p>

| Paso | S | R | Q anterior | Q siguiente |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | 0 | 0 | 1 |
| 2 | 0 | 0 | 1 | 1 |
| 3 | 0 | 1 | 1 | 0 |
| 4 | 0 | 0 | 0 | 0 |
| 5 | 1 | 0 | 0 | 1 |

### Resultado

```text
Q = 1, 1, 0, 0, 1
```

</details>

---

<a id="ejercicio4"></a>

## Ejercicio 4. Análisis de un latch D

Un latch D activo en alto presenta un estado inicial Q=0.

Determinar la salida para las siguientes entradas.

| Paso | EN | D |
|:---:|:---:|:---:|
| 1 | 0 | 1 |
| 2 | 1 | 1 |
| 3 | 1 | 0 |
| 4 | 0 | 1 |
| 5 | 1 | 1 |

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

Cuando EN=0, el latch conserva el estado.

Cuando EN=1, sigue el valor de D.

| Paso | EN | D | Q siguiente |
|:---:|:---:|:---:|:---:|
| 1 | 0 | 1 | 0 |
| 2 | 1 | 1 | 1 |
| 3 | 1 | 0 | 0 |
| 4 | 0 | 1 | 0 |
| 5 | 1 | 1 | 1 |

Se supone que cada combinación se aplica de manera estable
y que los cambios respetan los tiempos del dispositivo.

### Resultado

```text
Q = 0, 1, 0, 0, 1
```

</details>

---

<a id="ejercicio5"></a>

## Ejercicio 5. Frecuencia y ciclo de trabajo

Una señal de reloj permanece 3 ms en nivel alto
y 7 ms en nivel bajo.

Determinar:

- periodo;
- frecuencia;
- ciclo de trabajo.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

### Paso 1. Periodo

$$T=t_H+t_L$$

$$T=3+7=10\;ms$$

### Paso 2. Frecuencia

$$T=0.010\;s$$

$$f=\frac{1}{0.010}=100\;Hz$$

### Paso 3. Ciclo de trabajo

$$D=\frac{3}{10}\times100$$

$$D=30\%$$

### Resultados

| Magnitud | Resultado |
|---|---|
| Periodo | 10 ms |
| Frecuencia | 100 Hz |
| Ciclo de trabajo | 30 % |

</details>

---

<a id="ejercicio6"></a>

## Ejercicio 6. Temporizador NE555

Calcular los parámetros de un temporizador astable con:

```text
R1 = 10 kΩ

R2 = 20 kΩ

C = 10 µF
```

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

### Paso 1. Tiempo alto

$$t_H=0.693(R_1+R_2)C$$

$$t_H=0.693(10000+20000)(10\times10^{-6})$$

$$t_H=0.2079\;s$$

### Paso 2. Tiempo bajo

$$t_L=0.693R_2C$$

$$t_L=0.693(20000)(10\times10^{-6})$$

$$t_L=0.1386\;s$$

### Paso 3. Periodo

$$T=0.2079+0.1386$$

$$T=0.3465\;s$$

### Paso 4. Frecuencia

$$f=\frac{1}{0.3465}$$

$$f\approx2.89\;Hz$$

### Paso 5. Ciclo de trabajo

$$D=\frac{0.2079}{0.3465}\times100$$

$$D=60\%$$

### Resultados aproximados

| Magnitud | Resultado |
|---|---|
| Tiempo alto | 207.9 ms |
| Tiempo bajo | 138.6 ms |
| Periodo | 346.5 ms |
| Frecuencia | 2.89 Hz |
| Ciclo de trabajo | 60 % |

</details>

---

# 🟠 Ejercicios de la Semana 8

<a id="ejercicio7"></a>

## Ejercicio 7. Flip-flop D

Un flip-flop D recibe los siguientes valores
en cinco flancos activos:

```text
D = 0, 1, 0, 1, 1
```

Determinar la secuencia de salida.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

Se utiliza la ecuación:

$$Q^{+}=D$$

| Flanco | D | Q siguiente |
|:---:|:---:|:---:|
| 1 | 0 | 0 |
| 2 | 1 | 1 |
| 3 | 0 | 0 |
| 4 | 1 | 1 |
| 5 | 1 | 1 |

### Resultado

```text
Q = 0, 1, 0, 1, 1
```

</details>

---

<a id="ejercicio8"></a>

## Ejercicio 8. Flip-flop JK

Se tiene un estado inicial Q=1.

Se aplican las siguientes combinaciones en los flancos activos:

```text
(J,K) = 00, 11, 10, 01, 11
```

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

Ecuación característica:

$$Q^{+}=J\overline{Q}+\overline{K}Q$$

| Flanco | J | K | Q anterior | Q siguiente | Operación |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 0 | 0 | 1 | 1 | Mantener |
| 2 | 1 | 1 | 1 | 0 | Conmutar |
| 3 | 1 | 0 | 0 | 1 | Set |
| 4 | 0 | 1 | 1 | 0 | Reset |
| 5 | 1 | 1 | 0 | 1 | Conmutar |

### Resultado

```text
Q = 1, 0, 1, 0, 1
```

</details>

---

<a id="ejercicio9"></a>

## Ejercicio 9. Flip-flop T como divisor de frecuencia

Se dispone de un reloj de 2000 Hz conectado a un
flip-flop T cuya entrada T permanece en 1.

Determinar la frecuencia de salida.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

Como el estado cambia en cada flanco activo:

$$f_Q=\frac{f_{CLK}}{2}$$

Sustituyendo:

$$f_Q=\frac{2000}{2}$$

### Resultado

$$f_Q=1000\;Hz$$

La frecuencia de salida es de 1 kHz.

</details>

---

<a id="ejercicio10"></a>

## Ejercicio 10. Tabla de excitación

Determinar las entradas requeridas para realizar
la siguiente transición:

```text
Q presente = 1

Q siguiente = 0
```

Utilizando los flip-flops D, JK y T.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

Se consulta la tabla de excitación:

| Tipo | Entradas necesarias |
|---|---|
| D | D=0 |
| JK | J=X, K=1 |
| T | T=1 |

### Interpretación

- D debe recibir el valor 0.
- JK debe tener K=1.
- T debe conmutar el estado actual.

La X indica que J puede tomar cualquiera de los dos valores.

</details>

---

# 🔴 Ejercicios de la Semana 9

<a id="ejercicio11"></a>

## Ejercicio 11. Detector de secuencia 101

Utilizando el detector Mealy desarrollado en la Semana 9,
determinar la salida para la secuencia:

```text
110101
```

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

<p align="center">
  <img src="../assets/detector-101.svg"
       width="100%"
       alt="Detector de secuencia 101">
</p>

Se inicia en el estado S0.

| Paso | X | Estado presente | Estado siguiente | Z |
|:---:|:---:|:---:|:---:|:---:|
| 1 | 1 | S0 | S1 | 0 |
| 2 | 1 | S1 | S1 | 0 |
| 3 | 0 | S1 | S2 | 0 |
| 4 | 1 | S2 | S1 | 1 |
| 5 | 0 | S1 | S2 | 0 |
| 6 | 1 | S2 | S1 | 1 |

### Resultado

```text
Entrada: 1 1 0 1 0 1

Salida:  0 0 0 1 0 1
```

Se detecta la secuencia 101 en dos ocasiones:

- entre los bits 2 y 4;
- entre los bits 4 y 6.

Esto demuestra el funcionamiento del solapamiento.

</details>

---

<a id="ejercicio12"></a>

## Ejercicio 12. Análisis de un circuito secuencial

Se tiene un circuito compuesto por dos flip-flops D
con las siguientes ecuaciones:

$$D_1=Q_0$$

$$D_0=X$$

$$Z=Q_1Q_0$$

Determinar su funcionamiento.

<details>
<summary><strong>📖 Ver solución paso a paso</strong></summary>

### Paso 1. Ecuaciones del estado siguiente

Como se utilizan flip-flops D:

$$Q_1^{+}=Q_0$$

$$Q_0^{+}=X$$

### Paso 2. Tabla de estados

| Q1 | Q0 | X | Q1⁺ | Q0⁺ | Z |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 | 1 |

### Paso 3. Representación

```mermaid
flowchart LR

    X["Entrada X"] --> F0["Flip-flop D0"]

    F0 -->|Q0| F1["Flip-flop D1"]

    F0 --> A["AND"]

    F1 -->|Q1| A

    A --> Z["Salida Z"]

    CLK["Reloj común"] --> F0

    CLK --> F1
```

### Paso 4. Interpretación

El circuito almacena las dos últimas entradas binarias
capturadas mediante un registro de desplazamiento.

La salida Z se activa cuando ambos estados almacenados
son iguales a 1.

### Resultado

El circuito permite identificar dos unos consecutivos
en las entradas previamente capturadas.

Como Z depende únicamente del estado almacenado,
su salida corresponde al modelo Moore.

</details>

---

# ✅ Conclusión

Los ejercicios desarrollados permiten aplicar las fórmulas,
tablas de verdad, ecuaciones características y procedimientos
de diseño estudiados durante las semanas 5, 7, 8 y 9.

La práctica facilita la comprensión del funcionamiento de los
circuitos combinacionales y secuenciales, fortaleciendo
el análisis y la resolución de problemas digitales.

---

<div align="center">

**EJEMPLOS RESUELTOS — UNIDAD 2**

Sdier Emanuel Roblez Roblez

[⬅ Resumen de la Unidad](../resumen-unidad/README.md) |
[⬆ Volver al contenido](#contenido) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[🏠 Inicio del cuaderno](../../README.md)

</div>
