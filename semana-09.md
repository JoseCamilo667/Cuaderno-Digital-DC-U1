# 📘 Semana 9 · Circuitos Secuenciales Sincrónicos y Máquinas de Estados Finitos

> **🎯 Unidad:** 2 – Análisis de la lógica secuencial.  
> **💡 Resultado de aprendizaje (R2):** Diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

---

## 🚀 1. Introducción al Estado en Sistemas Sincrónicos

Un conjunto de **flip-flops** representa el estado global de un sistema digital en un instante dado. A diferencia de un elemento aislado de 1 bit, agrupar $n$ flip-flops permite codificar hasta $2^n$ estados distintos y gobernar su evolución con una señal de reloj común.

> 📌 **Diferencia clave:** En una máquina de estados finitos (FSM), la salida de un modelo **Moore** depende **solo del estado actual**, mientras que en un modelo **Mealy** depende tanto del **estado actual** como de las **entradas**.

- **Ejemplo conceptual:** En un semáforo controlado por reloj, el estado *Luz Verde* define la salida por sí solo (Moore); en cambio, si un detector de presencia activa el paso peatonal de inmediato al llegar al estado de espera, la salida reacciona también a la entrada (Mealy).

---

## ⚙️ 2. Máquinas de Estados Finitos: Moore y Mealy

Las FSM formalizan el comportamiento secuencial mediante estados, transiciones condicionadas por entradas y funciones de salida.

### 🌟 Modelos principales:
- 🟢 **Modelo de Moore:** Salida asociada al nodo/estado ($Z = g(\text{Estado})$); tiende a ser más estable frente a transitorios de entrada.
- 🔵 **Modelo de Mealy:** Salida asociada a las transiciones ($Z = g(\text{Estado}, X)$); suele requerir menos estados para el mismo comportamiento.
- 📊 **Diagrama característico:** Representa gráficamente estados, arcos de transición con etiquetas de entrada y valores de salida correspondientes.

### 📊 2.1. Comparación Rápida
| Aspecto | Modelo de Moore | Modelo de Mealy |
| :--- | :--- | :--- |
| **Dependencia de salida** | Solo estado actual | Estado actual y entradas |
| **Respuesta a entradas** | Sincronizada al cambio de estado | Puede reaccionar en el mismo ciclo |
| **Cantidad de estados** | Puede necesitar más estados | A menudo reduce estados |

---

## 🛠️ 3. Procedimiento Sistemático de Diseño Secuencial Sincrónico

Para traducir un requerimiento de control a hardware verificable se sigue un flujo ordenado:

1. 🗺️ **Diagrama de estados:** Definir estados, condiciones de transición y salidas esperadas.
2. 📋 **Tabla de estados:** Organizar estado presente, entrada, próximo estado y salida.
3. 🔢 **Asignación de estados:** Asignar códigos binarios a cada estado (por ejemplo, 2 flip-flops para hasta 4 estados).
4. 📈 **Tabla de excitación:** Determinar las entradas necesarias en los flip-flops para producir cada transición.
5. ✂️ **Ecuaciones de entrada:** Simplificar las funciones de excitación y salida mediante mapas de Karnaugh.
6. ⚡ **Circuito lógico:** Dibujar el esquema con flip-flops y compuertas combinacionales asociadas.

---

## 🧪 4. Ejemplo Guiado de Diseño (Detector de Secuencia `10`)

Supón un detector que activa una salida $Z = 1$ al reconocer la secuencia de entrada `1` seguida de `0`:

- **Estados propuestos:** $S_0$ (inicio/sin coincidencia), $S_1$ (se recibió `1`).
- **Asignación binaria (1 flip-flop D):** $S_0 = 0$, $S_1 = 1$.
- **Lógica de transición (ejemplo):** Desde $S_0$, con $X = 1$ pasa a $S_1$; desde $S_1$, con $X = 0$ produce salida activa (en Mealy) o transita a un estado de coincidencia (en Moore).

```text
Secuencia de entrada X:  0  1  0  1  1  0
Salida Mealy (ejemplo):  0  0  1  0  0  1