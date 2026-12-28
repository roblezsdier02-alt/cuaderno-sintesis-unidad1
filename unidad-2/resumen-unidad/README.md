<div align="center">

# 📚 RESUMEN GENERAL

## Unidad 2 — Diseño de Circuitos

**Análisis de lógica secuencial con diseño clásico**

[🏠 Inicio](../../README.md) |
[📑 Índice de la Unidad 2](../README.md#indice)

</div>

---

<a id="contenido"></a>

# 📑 Contenido

1. [Resumen de la Semana 5](#semana5)
2. [Resumen de la Semana 7](#semana7)
3. [Resumen de la Semana 8](#semana8)
4. [Resumen de la Semana 9](#semana9)
5. [Formulario general](#formulario)
6. [Circuitos integrados estudiados](#integrados)
7. [Errores frecuentes](#errores)
8. [Relación entre las semanas](#relacion)
9. [Lista de aprendizaje](#aprendizaje)
10. [Reflexión final](#reflexion)

---

# 🎯 Propósito del resumen

Esta sección reúne los conceptos, fórmulas, procedimientos y tablas
fundamentales estudiados durante las semanas 5, 7, 8 y 9.

Su finalidad es facilitar el repaso de los contenidos y permitir
una consulta rápida de los conocimientos relacionados con
los circuitos digitales.

---

<a id="semana5"></a>

# 🟢 Semana 5 — Selección y codificación de datos

<p align="center">
  <img src="../assets/bloques-combinacionales.svg"
       width="100%"
       alt="Resumen de circuitos combinacionales">
</p>

## Conceptos fundamentales

| Dispositivo | Función principal |
|---|---|
| Multiplexor | Selecciona una de varias entradas |
| Demultiplexor | Distribuye una entrada hacia una salida seleccionada |
| Codificador | Convierte una entrada activa en código binario |
| Decodificador | Identifica una salida mediante un código |
| Codificador de prioridad | Selecciona la entrada activa de mayor prioridad |
| Conversor BCD | Convierte un código decimal binario en señales de segmentos |

## Fórmulas importantes

Número de entradas de un multiplexor:

$$N=2^n$$

Multiplexor 2:1:

$$Y=\overline{S}I_0+SI_1$$

Multiplexor 4:1:

$$
Y=\overline{S_1}\overline{S_0}I_0+
\overline{S_1}S_0I_1+
S_1\overline{S_0}I_2+
S_1S_0I_3
$$

## Puntos importantes

- Los multiplexores seleccionan información.
- Los demultiplexores distribuyen información.
- Los codificadores generan códigos binarios.
- Los decodificadores activan una salida según un código.
- Algunas entradas y salidas de circuitos TTL son activas en bajo.

➡️ [Consultar Semana 5](../semana-5/README.md)

---

<a id="semana7"></a>

# 🔵 Semana 7 — Circuitos secuenciales y latches

<p align="center">
  <img src="../assets/combinacional-secuencial.svg"
       width="100%"
       alt="Comparación de circuitos digitales">
</p>

## Diferencia principal

| Circuitos combinacionales | Circuitos secuenciales |
|---|---|
| No almacenan estados | Almacenan estados |
| Dependen de las entradas actuales | Dependen de entradas y estados |
| No necesitan reloj | Los síncronos utilizan reloj |
| Ejemplo: sumador | Ejemplo: flip-flop |

## Tabla del latch SR

| Operación | NOR: S,R | NAND: S',R' |
|---|:---:|:---:|
| Memoria | 00 | 11 |
| Set | 10 | 01 |
| Reset | 01 | 10 |
| Prohibido | 11 | 00 |

<p align="center">
  <img src="../assets/latch-sr.svg"
       width="100%"
       alt="Funcionamiento del latch SR">
</p>

## Latch D

| EN | D | Q siguiente |
|:---:|:---:|:---:|
| 0 | X | Q anterior |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

Ecuación característica:

$$Q^{+}=EN\cdot D+\overline{EN}Q$$

## Parámetros temporales

| Concepto | Significado |
|---|---|
| Periodo | Tiempo de un ciclo |
| Frecuencia | Número de ciclos por segundo |
| Setup | Estabilidad del dato antes del flanco |
| Hold | Estabilidad del dato después del flanco |
| Propagación | Tiempo de respuesta de la salida |
| Metaestabilidad | Condición transitoria de estabilización incierta |

<p align="center">
  <img src="../assets/reloj-tiempo.svg"
       width="100%"
       alt="Señal de reloj y temporización">
</p>

➡️ [Consultar Semana 7](../semana-7/README.md)

---

<a id="semana8"></a>

# 🟠 Semana 8 — Flip-flops D, JK y T

<p align="center">
  <img src="../assets/flipflops-d-jk-t.svg"
       width="100%"
       alt="Comparación entre flip-flops">
</p>

## Ecuaciones características

| Tipo | Ecuación | Función |
|:---:|---|---|
| D | Q⁺=D | Almacenar datos |
| JK | Q⁺=JQ'+K'Q | Mantener, establecer, borrar o conmutar |
| T | Q⁺=T⊕Q | Mantener o conmutar |

## Tabla característica del flip-flop JK

| J | K | Q siguiente | Operación |
|:---:|:---:|:---:|---|
| 0 | 0 | Q | Mantener |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Q' | Toggle |

## Tabla característica del flip-flop T

| T | Q siguiente |
|:---:|:---:|
| 0 | Q |
| 1 | Q' |

## Tabla general de excitación

| Q | Q⁺ | D | J | K | T |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | X | 0 |
| 0 | 1 | 1 | 1 | X | 1 |
| 1 | 0 | 0 | X | 1 | 1 |
| 1 | 1 | 1 | X | 0 | 0 |

## Diferencia entre latch y flip-flop

<p align="center">
  <img src="../assets/latch-flipflop-tiempo.svg"
       width="100%"
       alt="Comparación temporal entre latch y flip-flop">
</p>

- El latch responde al nivel activo de habilitación.
- El flip-flop responde al flanco activo del reloj.

## Entradas asíncronas

| Entrada | Función |
|---|---|
| PRE | Establece Q=1 |
| CLR | Establece Q=0 |

Debe verificarse si estas entradas son activas en alto
o en bajo según el dispositivo empleado.

## Conversiones

| Disponible | Deseado | Conexión |
|---|---|---|
| JK | T | J=K=T |
| D | T | D=T⊕Q |
| D | JK | D=JQ'+K'Q |
| JK | D | J=D, K=D' |

➡️ [Consultar Semana 8](../semana-8/README.md)

---

<a id="semana9"></a>

# 🔴 Semana 9 — Diseño secuencial síncrono

<p align="center">
  <img src="../assets/moore-mealy.svg"
       width="100%"
       alt="Modelos de máquinas de estados">
</p>

## Máquinas de estados finitos

| Concepto | Descripción |
|---|---|
| Estado | Información almacenada |
| Transición | Cambio de estado |
| Estado inicial | Punto de inicio del sistema |
| Entrada | Información recibida |
| Salida | Resultado generado |
| FSM | Máquina de estados finitos |

## Moore y Mealy

| Característica | Moore | Mealy |
|---|---|---|
| Salida | Z=g(Q) | Z=g(Q,X) |
| Dependencia | Estado | Estado y entrada |
| Representación | Dentro del estado | En la transición |

## Procedimiento de diseño

```mermaid
flowchart TD

    A["Definir problema"]
    --> B["Entradas y salidas"]

    B --> C["Estados"]

    C --> D["Diagrama de estados"]

    D --> E["Tabla de estados"]

    E --> F["Asignación binaria"]

    F --> G["Tabla de excitación"]

    G --> H["Mapas de Karnaugh"]

    H --> I["Implementación"]

    I --> J["Verificación"]
```

## Detector de secuencia 101

<p align="center">
  <img src="../assets/detector-101.svg"
       width="100%"
       alt="Detector de secuencia Mealy">
</p>

Ecuaciones obtenidas:

$$D_1=\overline{Q_1}Q_0\overline{X}$$

$$D_0=X(\overline{Q_1}+\overline{Q_0})$$

$$Z=Q_1\overline{Q_0}X$$

➡️ [Consultar Semana 9](../semana-9/README.md)

---

<a id="formulario"></a>

# 📐 Formulario general

## Periodo

$$T=t_H+t_L$$

## Frecuencia

$$f=\frac{1}{T}$$

## Ciclo de trabajo

$$D=\frac{t_H}{T}\times100\%$$

## Temporizador NE555 en modo astable

$$t_H\approx0.693(R_1+R_2)C$$

$$t_L\approx0.693R_2C$$

$$T\approx0.693(R_1+2R_2)C$$

$$f\approx\frac{1.44}{(R_1+2R_2)C}$$

## Latch SR NOR

Para combinaciones válidas:

$$Q^{+}=S+\overline{R}Q$$

## Latch D

$$Q^{+}=EN\cdot D+\overline{EN}Q$$

## Flip-flop D

$$Q^{+}=D$$

## Flip-flop JK

$$Q^{+}=J\overline{Q}+\overline{K}Q$$

## Flip-flop T

$$Q^{+}=T\oplus Q$$

## División de frecuencia

Para T=1:

$$f_Q=\frac{f_{CLK}}{2}$$

## Número máximo de estados

$$N=2^n$$

## Flip-flops mínimos con codificación binaria

$$n=\lceil\log_2(N)\rceil$$

## Estado siguiente

$$Q^{+}=f(Q,X)$$

## Salida Moore

$$Z=g(Q)$$

## Salida Mealy

$$Z=g(Q,X)$$

---

<a id="integrados"></a>

# 🔌 Circuitos integrados estudiados

| Componente | Función | Hoja de datos |
|---|---|:---:|
| 74LS138 | Decodificador 3:8 | [Consultar](https://www.ti.com/product/SN74LS138) |
| 74LS148 | Codificador de prioridad 8:3 | [Consultar](https://www.ti.com/product/SN74LS148) |
| 74LS151 | Multiplexor 8:1 | [Consultar](https://www.ti.com/product/SN74LS151) |
| 74LS153 | Multiplexor doble 4:1 | [Consultar](https://www.ti.com/product/SN74LS153) |
| 74LS47 | Decodificador BCD a 7 segmentos | [Consultar](https://www.ti.com/product/SN74LS47) |
| SN74LS74A | Flip-flop D doble | [Consultar](https://www.ti.com/product/SN74LS74A) |
| SN74LS76A | Flip-flop JK doble | [Consultar](https://www.ti.com/product/SN74LS76A) |
| NE555 | Temporizador | [Consultar](https://www.ti.com/product/NE555) |

---

<a id="errores"></a>

# ⚠️ Errores frecuentes

| Error | Corrección |
|---|---|
| Confundir MUX y DEMUX | El MUX selecciona y el DEMUX distribuye |
| Ignorar las señales activas en bajo | Verificar las polaridades del integrado |
| Activar la condición prohibida de un latch SR | Evitar 11 en NOR y 00 en NAND |
| Confundir latch y flip-flop | Distinguir nivel y flanco |
| Confundir frecuencia y periodo | Aplicar f=1/T |
| Utilizar indistintamente las tablas características y de excitación | Diferenciar análisis y diseño |
| Confundir Moore y Mealy | Identificar de qué variables depende la salida |
| No definir el estado inicial | Incorporar un mecanismo de reset |
| Ignorar los estados no utilizados | Definir su comportamiento según el diseño |
| No verificar el circuito final | Comparar la respuesta con la especificación |

---

<a id="relacion"></a>

# 🔗 Relación entre las semanas

```mermaid
flowchart TD

    A["🟢 Semana 5<br/>Seleccionar y distribuir información"]

    A --> B["🔵 Semana 7<br/>Almacenar información"]

    B --> C["🟠 Semana 8<br/>Actualizar estados de forma síncrona"]

    C --> D["🔴 Semana 9<br/>Diseñar sistemas secuenciales"]
```

Los contenidos se complementan progresivamente para comprender
el funcionamiento de sistemas digitales con memoria.

---

<a id="aprendizaje"></a>

# ✅ Lista de aprendizaje

## Semana 5

- [ ] Comprendo cómo funciona un multiplexor.
- [ ] Diferencio un codificador de un decodificador.
- [ ] Interpreto señales activas en bajo.
- [ ] Comprendo el funcionamiento de un display de siete segmentos.

## Semana 7

- [ ] Diferencio circuitos combinacionales y secuenciales.
- [ ] Comprendo el funcionamiento del latch SR.
- [ ] Comprendo el funcionamiento del latch D.
- [ ] Calculo frecuencia, periodo y ciclo de trabajo.

## Semana 8

- [ ] Interpreto las tablas características.
- [ ] Comprendo los flip-flops D, JK y T.
- [ ] Utilizo tablas de excitación.
- [ ] Interpreto diagramas temporales.

## Semana 9

- [ ] Diferencio Moore y Mealy.
- [ ] Construyo diagramas de estados.
- [ ] Elaboro tablas de transición.
- [ ] Simplifico funciones mediante Karnaugh.
- [ ] Comprendo el detector de secuencia 101.

---

<a id="reflexion"></a>

# 🧠 Reflexión final

Los contenidos estudiados permiten comprender que un circuito digital
no se limita a realizar operaciones lógicas.

También puede almacenar información, conservar estados y responder
a eventos o secuencias de entradas.

El aprendizaje de los latches, flip-flops y máquinas de estados
complementa los fundamentos adquiridos durante la Unidad 1
y permite avanzar hacia el diseño de sistemas digitales de
mayor complejidad.

---

<div align="center">

**RESUMEN GENERAL — UNIDAD 2**

Sdier Emanuel Roblez Roblez

[⬅ Semana 9](../semana-9/README.md) |
[⬆ Volver al contenido](#contenido) |
[📑 Índice de la Unidad 2](../README.md#indice) |
[Ejemplos resueltos ➡](../ejemplos-resueltos/README.md)

</div>
