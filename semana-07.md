# 📘 Semana 7 · Latches y Señal de Reloj: El Circuito que Recuerda

> **🎯 Unidad:** 2 – Análisis de la lógica secuencial.  
> **💡 Resultado de aprendizaje (R2):** Diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

---

## 🚀 1. Introducción y Objetivo de la Clase

Explicar cómo un circuito con **realimentación** almacena un bit, construir el **latch SR** y el **latch D** con compuertas universales y trazar su diagrama de tiempos, incluida la señal de reloj generada con un **NE555**.

---

## ⚙️ 2. Combinacional frente a Secuencial

La diferencia fundamental entre ambos tipos de circuitos radica en la existencia de memoria:

### 🌟 Características principales:
- 🚫 **Combinacional ($Y = f(X)$):** La salida depende únicamente de la entrada presente.
- 🧠 **Secuencial ($Y = f(X, \text{estado})$):** La salida depende de la entrada actual y del **estado guardado**.
- 🔁 **Realimentación:** El estado se guarda haciendo que la salida vuelva a entrar al circuito (bloque de memoria).

---

## 🔁 3. El Lazo: Dos Inversores que se Sostienen

Un lazo cerrado de dos compuertas inversoras hace que cada inversor sostenga al otro, generando un circuito **biestable** (capaz de almacenar **1 bit**):

- 🔋 **Estado 1:** $Q = 1$ (5 V) y $Q' = 0$ (0 V).
- 🪫 **Estado 2:** $Q = 0$ (0 V) y $Q' = 1$ (5 V).

### ⚖️ 3.1. Par memoriza, impar oscila
- 🟢 **Número par de inversores:** El valor vuelve igual → **Estable (Memoria)**.
- 🟠 **Número impar de inversores:** El valor vuelve invertido → **Nunca se estabiliza (Oscilador)**.

---

## 🔌 4. NOR y NAND: Inversores con Interruptor

Para controlar el bit almacenado en el lazo, se utilizan compuertas universales:

- **Compuerta NOR:**
  - **Reposo `0`:** Invierte la otra entrada ($A \rightarrow A'$).
  - **Activa `1`:** Fuerza siempre la salida a `0`.
- **Compuerta NAND:**
  - **Reposo `1`:** Invierte la otra entrada ($A \rightarrow A'$).
  - **Activa `0`:** Fuerza siempre la salida a `1`.

---

## 🧩 5. Latch SR con Compuertas NOR

Se construye cruzando dos compuertas **NOR** con entradas activas en alto (`1`).

### 📊 5.1. Tabla de Verdad
| 🌐 $S$ | 🌐 $R$ | ➕ $Q^+$ | 📦 $Q'^+$ | ⚙️ Acción |
| :---: | :---: | :---: | :---: | :--- |
| 0 | 0 | **$Q$** | **$Q'$** | Memoria |
| 1 | 0 | **1** | **0** | Set |
| 0 | 1 | **0** | **1** | Reset |
| 1 | 1 | **0** | **0** | 🚫 Prohibido |

---

### 📐 5.2. Ecuación Característica y Estado Prohibido
- **Ecuación característica:**
  $$Q^+ = S + R' \cdot Q \quad (\text{con } S \cdot R = 0)$$

> ⚠️ **¿Por qué $S = R = 1$ es prohibido?**  
> Porque $Q = Q' = 0$ (dejan de ser complementarias, ya que $Q'$ sale de otra compuerta con su propia entrada). Al soltar $S$ y $R$ a la vez se produce una **carrera** y el resultado final es al azar.

---

## 🧩 6. Latch S'R' con Compuertas NAND

Utiliza dos compuertas **NAND** acopladas en cruz. Sus entradas son **activas en bajo (`0`)**, por lo que su estado de reposo es $S' = R' = 1$.

### 📊 6.1. Tabla de Verdad
| 🌐 $S'$ | 🌐 $R'$ | ➕ $Q^+$ | 📦 $Q'^+$ | ⚙️ Acción |
| :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | **$Q$** | **$Q'$** | Memoria |
| 0 | 1 | **1** | **0** | Set |
| 1 | 0 | **0** | **1** | Reset |
| 0 | 0 | **1** | **1** | 🚫 Prohibido |

---

## 🛡️ 7. Latch D (Elimina el Estado Prohibido)

Añade una etapa de **Control** delante de un latch S'R'. Se implementa con **4 compuertas NAND** (un solo circuito integrado **74LS00**).

### 📊 7.1. Tabla de Verdad
| 🌐 $EN$ | 🌐 $D$ | ➕ $Q^+$ | ⚙️ Acción |
| :---: | :---: | :---: | :--- |
| 0 | X | **$Q$** | Retiene |
| 1 | 0 | **0** | Copia $D$ |
| 1 | 1 | **1** | Copia $D$ |

- 🔓 **$EN = 1$:** Modo transparente (la salida copia a $D$).
- 🔒 **$EN = 0$:** Retiene el último dato guardado.
- ✅ **Sin estado prohibido.**

---

## ⏱️ 8. La Señal de Reloj y Tiempos de un Latch

Parámetros principales de una señal de reloj periódica:

- **Período ($T$):** Duración de un ciclo completo ($T = t_H + t_L$).
- **Flanco de subida / bajada:** Transición de `0 → 1` y de `1 → 0`.
- **Frecuencia:**
  $$f = \frac{1}{T}$$
- **Ciclo de trabajo:**
  $$D = \frac{t_H}{T} \times 100\%$$

### ⏳ 8.1. Tiempos que limitan a un latch
- **$t_{pd}$ (retardo de propagación):** Retardo desde la entrada hasta la salida.
- **$t_{su}$ (*setup time*):** Tiempo que $D$ debe estar estable **antes** de que $EN$ baje.
- **$t_h$ (*hold time*):** Tiempo que $D$ debe estar estable **después** de que $EN$ baje.
- ⚠️ Violar $t_{su}$ o $t_h$ puede provocar **metaestabilidad**.

---

## 🔧 9. Generar el Reloj: NE555 Astable

Circuito oscilador astable alimentado a **+5 V** (con capacitor recomendado de $10\text{ nF}$ en el pin 5):

### 📐 9.1. Fórmulas de diseño
$$t_H = 0,693 \cdot (R_1 + R_2) \cdot C$$
$$t_L = 0,693 \cdot R_2 \cdot C$$
$$f = \frac{1,44}{(R_1 + 2R_2) \cdot C}$$
```[cite: 2, 4, 5, 6, 7, 8, 9, 10, 12, 13, 14, 15]
