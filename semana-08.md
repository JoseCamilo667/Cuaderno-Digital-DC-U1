# 📘 Semana 8 · Flip-Flops Disparados por Flanco y Entradas Asíncronas

> **🎯 Unidad:** 2 – Análisis de la lógica secuencial.  
> **💡 Resultado de aprendizaje (R2):** Diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

---

## 🚀 1. Introducción y Limitación del Latch

El **latch** responde mientras la señal de habilitación permanece activa (control por nivel) y no en un instante definido. En sistemas digitales complejos, esto dificulta la predictibilidad porque cualquier ruido o cambio tardío en la entrada durante la ventana activa puede alterar el estado guardado.

> 📌 **Diferencia clave:** La **sincronización por flanco** es la condición para que un sistema digital complejo sea predecible, ya que el muestreo ocurre en una transición puntual de reloj y no durante todo el nivel.

- **Ejemplo práctico de contraste:** Si un dato $D$ cambia dos veces mientras $EN = 1$, un latch transparente refleja ambos cambios en $Q$; un flip-flop disparado por flanco solo captura el valor presente en el instante exacto del flanco activo.

---

## ⚙️ 2. Flip-Flops Disparados por Flanco

Los flip-flops capturan información únicamente en **flancos de subida** ($\uparrow$, `0 → 1`) o **flancos de bajada** ($\downarrow$, `1 → 0`) de la señal de reloj, lo que permite encadenar etapas sin condiciones de carrera.

### 🌟 Tipos principales:
- ⚡ **Flip-flop D:** Almacena en el flanco activo el valor presente en la entrada $D$ ($Q^+ = D$).
- 🔀 **Flip-flop JK:** Evita el estado prohibido del latch SR; cuando $J = K = 1$, conmuta ($Q^+ = Q'$)[cite: 20].
- 🔁 **Flip-flop T:** Actúa como divisor o conmutador controlado por $T$; si $T = 1$ invierte su estado y si $T = 0$ lo conserva[cite: 20].
- 🔄 **Conversión entre tipos:** Permite implementar un tipo de flip-flop a partir de otro añadiendo lógica combinacional de entrada (por ejemplo, construir un flip-flop D o T usando un JK)[cite: 20].

### 📊 2.1. Ejemplos de Tablas Características
| Tipo | Entradas / Condición | $Q^+$ | Comportamiento |
| :--- | :--- | :---: | :--- |
| **D** | $D = 0$ / $D = 1$ | $0$ / $1$ | Carga el dato en el flanco |
| **JK** | $J=0, K=0$ / $J=1, K=1$ | $Q$ / $Q'$ | Memoria / Conmuta (toggle) |
| **T** | $T=0$ / $T=1$ | $Q$ / $Q'$ | Retiene / Conmuta (toggle)[cite: 20] |

---

## 🧩 3. Entradas Asíncronas

Las entradas asíncronas fuerzan un estado inmediato sin esperar al flanco de reloj; suelen emplearse para inicializar registros o limpiar errores al encender el sistema[cite: 20].

- 🔼 **Preajuste (*Preset* / $PRE$):** Fija la salida a un estado inicial definido (por ejemplo, $Q = 1$)[cite: 20].
- 🔽 **Borrado (*Clear* / $CLR$):** Restablece la salida a cero (por ejemplo, $Q = 0$)[cite: 20].

- **Ejemplo de uso:** Al energizar un contador de 4 bits, activar *Clear* lleva todas las salidas a `0000` antes del primer pulso de reloj[cite: 20].

---

## 📊 4. Tablas Característica y de Excitación

Ambas tablas son herramientas complementarias para el análisis y el diseño secuencial clásico[cite: 20]:

- **Tabla característica:** Dado el estado actual $Q$ y las entradas, predice el próximo estado $Q^+$ (útil para verificar diagramas de tiempos)[cite: 20].
- **Tabla de excitación:** Dados $Q$ y el próximo estado deseado $Q^+$, indica qué estímulos deben aplicarse en las entradas (base para síntesis con mapas de Karnaugh)[cite: 20].

### 🧪 4.1. Ejemplo de Transición con Tabla de Excitación
```text
Transición deseada: Q = 0  -->  Q+ = 1
- Flip-flop D:  D = 1
- Flip-flop JK: J = 1, K = X   (X = no importa)
- Flip-flop T:  T = 1 (si es conmutación requerida)