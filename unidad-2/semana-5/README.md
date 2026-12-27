<div align="center">

# 🟢 SEMANA 5

## Selección, distribución y codificación de datos

**Diseño de Circuitos — Cuaderno Digital de Síntesis**

[🏠 Inicio](../../README.md) |
[📑 Índice de la Unidad 2](../README.md#indice)

</div>

---

> Esta semana corresponde a la Unidad 1 según el sílabo y se incorpora
> como antecedente para el estudio de circuitos secuenciales.

<a id="contenido"></a>

## 📑 Contenido

1. [Introducción](#introduccion)
2. [Multiplexores](#multiplexores)
3. [Demultiplexores](#demultiplexores)
4. [Decodificadores](#decodificadores)
5. [Codificadores](#codificadores)
6. [Display de siete segmentos](#display)
7. [Implementación de funciones booleanas](#implementacion)
8. [Expansión de multiplexores](#expansion)
9. [Resumen comparativo](#resumen)
10. [Conclusión](#conclusion)

---

<a id="introduccion"></a>

# 1. Introducción

Los circuitos combinacionales permiten procesar, seleccionar, distribuir
y transformar información digital.

Su funcionamiento depende exclusivamente de los valores presentes
en sus entradas.

Entre los principales dispositivos utilizados para el encaminamiento
de información se encuentran:

- multiplexores;
- demultiplexores;
- codificadores;
- decodificadores.

<p align="center">
  <img src="../assets/bloques-combinacionales.svg"
       width="100%"
       alt="Circuitos combinacionales de selección y codificación">
</p>

---

<a id="multiplexores"></a>

# 2. Multiplexores (MUX)

Un multiplexor es un circuito combinacional que permite seleccionar
una de varias entradas de datos y conducirla hacia una única salida.

Puede compararse con un selector digital controlado mediante señales
binarias.

```mermaid
flowchart LR

    I0["Entrada I0"] --> M["Multiplexor"]
    I1["Entrada I1"] --> M
    I2["Entrada I2"] --> M
    I3["Entrada I3"] --> M

    S["Selectores S1 y S0"] --> M

    M --> Y["Salida Y"]
```

## 2.1. Líneas de selección

La cantidad de entradas que pueden seleccionarse depende del número
de líneas de selección.

```text
Número de entradas = 2ⁿ
```

Donde:

- `n` representa el número de líneas de selección.

| Entradas | Líneas de selección |
|:---:|:---:|
| 2 | 1 |
| 4 | 2 |
| 8 | 3 |
| 16 | 4 |

## 2.2. Multiplexor 2:1

Posee:

- dos entradas de datos;
- una línea de selección;
- una salida.

| S | Salida Y |
|:---:|:---:|
| 0 | I0 |
| 1 | I1 |

Su expresión lógica es:

$$Y=\overline{S}I_0+SI_1$$

## 2.3. Multiplexor 4:1

Utiliza cuatro entradas de datos y dos líneas de selección.

| S1 | S0 | Salida Y |
|:---:|:---:|:---:|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

La expresión booleana correspondiente es:

$$
Y=\overline{S_1}\overline{S_0}I_0+
\overline{S_1}S_0I_1+
S_1\overline{S_0}I_2+
S_1S_0I_3
$$

## 2.4. Circuitos integrados

### 74LS153

Contiene dos multiplexores de cuatro entradas.

Características:

- dos multiplexores 4:1;
- líneas de selección compartidas;
- habilitaciones independientes activas en bajo;
- una salida por multiplexor.

### 74LS151

Es un selector de datos de ocho entradas.

Utiliza tres señales de selección para determinar qué entrada
se transmite hacia la salida correspondiente.

## Aplicaciones

- selección de sensores;
- encaminamiento de información;
- sistemas de comunicación;
- implementación de funciones booleanas;
- selección de datos dentro de un procesador.

---

<a id="demultiplexores"></a>

# 3. Demultiplexores (DEMUX)

Un demultiplexor realiza la operación de distribución de información.

Recibe una entrada de datos y la dirige hacia una de varias salidas,
dependiendo de las líneas de selección.

```mermaid
flowchart LR

    D["Entrada D"] --> M["DEMUX 1:4"]

    S["S1 y S0"] --> M

    M --> Y0["Salida Y0"]
    M --> Y1["Salida Y1"]
    M --> Y2["Salida Y2"]
    M --> Y3["Salida Y3"]
```

## Tabla de funcionamiento ideal

| S1 | S0 | Y0 | Y1 | Y2 | Y3 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | D | 0 | 0 | 0 |
| 0 | 1 | 0 | D | 0 | 0 |
| 1 | 0 | 0 | 0 | D | 0 |
| 1 | 1 | 0 | 0 | 0 | D |

## Funciones lógicas

$$Y_0=D\overline{S_1}\overline{S_0}$$

$$Y_1=D\overline{S_1}S_0$$

$$Y_2=DS_1\overline{S_0}$$

$$Y_3=DS_1S_0$$

Un decodificador con entrada de habilitación puede utilizarse también
como demultiplexor.

Por ejemplo, el circuito integrado 74LS138 puede distribuir una señal
mediante su entrada de habilitación, considerando que sus salidas
son activas en bajo.

---

<a id="decodificadores"></a>

# 4. Decodificadores

Un decodificador convierte un código binario en una señal que identifica
una de varias salidas.

Para `n` entradas pueden existir hasta `2ⁿ` salidas.

## 4.1. Decodificador 2:4

| A | B | Y0 | Y1 | Y2 | Y3 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

La tabla representa un decodificador ideal con salidas activas en alto.

Sus expresiones booleanas son:

```text
Y0 = A'B'
Y1 = A'B
Y2 = AB'
Y3 = AB
```

Cada salida representa un minitérmino.

## 4.2. Circuito integrado 74LS138

El 74LS138 es un decodificador de tres entradas y ocho salidas.

Características principales:

- tres entradas de selección;
- ocho salidas;
- tres entradas de habilitación;
- salidas activas en bajo.

Para habilitarlo se requiere:

```text
G1 = 1

G2A' = 0

G2B' = 0
```

Cuando está habilitado, únicamente la salida seleccionada toma
el valor lógico `0`.

| Código binario | Salida seleccionada en bajo |
|:---:|:---:|
| 000 | Y0 |
| 001 | Y1 |
| 010 | Y2 |
| 011 | Y3 |
| 100 | Y4 |
| 101 | Y5 |
| 110 | Y6 |
| 111 | Y7 |

> Se debe diferenciar entre una salida activa en alto y una salida
> activa en bajo al interpretar las hojas de datos.

---

<a id="codificadores"></a>

# 5. Codificadores

Un codificador transforma la información de una entrada activa
en un código binario.

Puede considerarse la operación inversa de un decodificador
cuando solamente existe una entrada activa.

## 5.1. Codificador ideal 8:3

| Entrada activa | Código de salida |
|:---:|:---:|
| I0 | 000 |
| I1 | 001 |
| I2 | 010 |
| I3 | 011 |
| I4 | 100 |
| I5 | 101 |
| I6 | 110 |
| I7 | 111 |

## 5.2. Codificador de prioridad

Cuando se activan varias entradas al mismo tiempo, el codificador
de prioridad determina cuál tiene preferencia.

### Circuito integrado 74LS148

Es un codificador de prioridad de ocho entradas y tres salidas.

Características:

- entradas activas en bajo;
- salidas de código invertidas;
- prioridad de la entrada de mayor índice;
- señales de habilitación.

Si la entrada I6 es la de mayor prioridad activa, el código
binario esperado es:

```text
6 = 110
```

Sin embargo, como las salidas de código del 74LS148 están invertidas,
se obtiene físicamente:

```text
001
```

Al invertir las tres salidas se recupera el código correspondiente:

```text
110
```

---

<a id="display"></a>

# 6. Conversión BCD a display de siete segmentos

El código BCD permite representar cada dígito decimal mediante
cuatro bits.

Un display de siete segmentos está formado por siete elementos
luminosos identificados mediante las letras:

```text
a, b, c, d, e, f, g
```

La combinación de estos segmentos permite representar números decimales.

<p align="center">
  <img src="../assets/display-7-segmentos.svg"
       width="100%"
       alt="Representación de un display de siete segmentos">
</p>

## 6.1. Tabla BCD

| Decimal | Código BCD | Segmentos encendidos |
|:---:|:---:|---|
| 0 | 0000 | a, b, c, d, e, f |
| 1 | 0001 | b, c |
| 2 | 0010 | a, b, d, e, g |
| 3 | 0011 | a, b, c, d, g |
| 4 | 0100 | b, c, f, g |
| 5 | 0101 | a, c, d, f, g |
| 6 | 0110 | a, c, d, e, f, g |
| 7 | 0111 | a, b, c |
| 8 | 1000 | a, b, c, d, e, f, g |
| 9 | 1001 | a, b, c, d, f, g |

## 6.2. Tipos de display

### Ánodo común

Los ánodos de los segmentos se conectan a una alimentación común.

Un segmento se enciende cuando existe un camino adecuado
para la circulación de corriente hacia un nivel bajo.

### Cátodo común

Los cátodos de los segmentos se conectan a tierra.

Los segmentos se activan mediante una señal que suministra
corriente hacia sus ánodos.

## 6.3. Circuito integrado 74LS47

El 74LS47 es un decodificador BCD a siete segmentos diseñado
para controlar displays de ánodo común.

Sus salidas son activas en bajo y de colector abierto.

```mermaid
flowchart LR

    A["Código BCD"] --> B["74LS47"]

    B --> C["Resistencias limitadoras"]

    C --> D["Display de ánodo común"]
```

Para proteger los segmentos se utiliza una resistencia
limitadora de corriente por cada segmento.

## Ejemplo de cálculo

Suponiendo una alimentación de 5 V, una caída de tensión
del LED de 2 V y una corriente objetivo de 10 mA:

$$R=\frac{V}{I}$$

$$R=\frac{5-2}{0.010}$$

$$R=300\;\Omega$$

Un valor comercial cercano es:

```text
330 Ω
```

Este cálculo es aproximado. En una implementación real también
debe considerarse la caída de tensión del controlador y los
límites eléctricos establecidos por el fabricante.

---

<a id="implementacion"></a>

# 7. Implementación de funciones booleanas mediante MUX

Los multiplexores pueden utilizarse para implementar funciones
booleanas sin construir directamente todas las compuertas
de la expresión original.

## Ejemplo resuelto

Implementar la función:

$$F(A,B,C)=\sum m(1,2,6,7)$$

### Paso 1. Construir la tabla de verdad

| A | B | C | F |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

### Paso 2. Implementación con MUX 8:1

Se utilizan las tres variables como selectores.

| Entrada | Valor |
|:---:|:---:|
| I0 | 0 |
| I1 | 1 |
| I2 | 1 |
| I3 | 0 |
| I4 | 0 |
| I5 | 0 |
| I6 | 1 |
| I7 | 1 |

### Paso 3. Implementación con MUX 4:1

Se seleccionan las variables A y B.

La variable C permanece como variable residual.

| A | B | F cuando C=0 | F cuando C=1 | Entrada MUX |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 1 | C |
| 0 | 1 | 1 | 0 | C' |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

Por tanto:

```text
I0 = C

I1 = C'

I2 = 0

I3 = 1
```

<p align="center">
  <img src="../assets/mux-funcion.svg"
       width="100%"
       alt="Implementación de una función booleana mediante MUX">
</p>

La expresión simplificada equivalente es:

$$F=AB+B\overline{C}+\overline{A}\overline{B}C$$

### Resultado

La misma función puede implementarse utilizando:

- compuertas lógicas;
- un multiplexor 8:1;
- un multiplexor 4:1;
- un decodificador y lógica adicional.

---

<a id="expansion"></a>

# 8. Expansión de multiplexores

Cuando se necesita seleccionar una cantidad mayor de entradas,
se pueden combinar varios multiplexores.

Por ejemplo, un multiplexor de ocho entradas puede construirse
mediante dos multiplexores 4:1 y un multiplexor 2:1.

```mermaid
flowchart LR

    A["I0 - I3"] --> M1["MUX 4:1"]

    B["I4 - I7"] --> M2["MUX 4:1"]

    S["S1 y S0"] --> M1
    S --> M2

    M1 --> M3["MUX 2:1"]
    M2 --> M3

    T["S2"] --> M3

    M3 --> F["Salida"]
```

Las líneas S1 y S0 seleccionan una entrada dentro de cada grupo.

La línea S2 determina cuál de los dos grupos se conecta
a la salida final.

---

<a id="resumen"></a>

# 9. Resumen comparativo

| Dispositivo | Función | Entradas y salidas |
|---|---|---|
| MUX | Seleccionar información | Varias entradas y una salida |
| DEMUX | Distribuir información | Una entrada y varias salidas |
| Codificador | Convertir una entrada activa en código | Varias líneas hacia un código |
| Decodificador | Identificar una línea mediante un código | Código binario hacia varias líneas |
| 74LS148 | Codificador de prioridad | 8 entradas y 3 salidas de código |
| 74LS138 | Decodificador | 3 entradas y 8 salidas de selección |
| 74LS153 | Multiplexor doble | Dos MUX 4:1 |
| 74LS47 | Decodificador BCD | 4 bits y 7 señales de segmentos |

---

<a id="conclusion"></a>

# 10. Conclusión

Los multiplexores, demultiplexores, codificadores y decodificadores
constituyen elementos fundamentales de los sistemas digitales.

Estos dispositivos permiten seleccionar, distribuir y representar
información de manera organizada.

El conocimiento de sus características, tablas de verdad y polaridades
facilita la implementación de circuitos digitales y constituye una base
para comprender sistemas más complejos.

---

# 📚 Referencias bibliográficas

- Universidad Nacional de Loja. Material académico de Diseño de Circuitos, semana 5.
- Carpinelli, J. D. (2023). *An Introduction to Digital Logic Design*. [Consultar libro](https://digitalcommons.njit.edu/oat/1/).
- Texas Instruments. [SN74LS138](https://www.ti.com/product/SN74LS138).
- Texas Instruments. [SN74LS148](https://www.ti.com/product/SN74LS148).
- Texas Instruments. [SN74LS151](https://www.ti.com/product/SN74LS151).
- Texas Instruments. [SN74LS153](https://www.ti.com/product/SN74LS153).
- Texas Instruments. [SN74LS47](https://www.ti.com/product/SN74LS47).

---

<div align="center">

**Diseño de Circuitos — Semana 5**

Sdier Emanuel Roblez Roblez

[⬆️ Volver al contenido](#contenido) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[Semana 7 ➡️](../semana-7/README.md)

</div>
