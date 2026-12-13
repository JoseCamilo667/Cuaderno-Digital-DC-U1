# 📘 Semana 8 · Flip-Flops Disparados por Flanco y Entradas Asíncronas

> **🎯 Unidad:** 2 – Análisis de la lógica secuencial.  
> **💡 Resultado de aprendizaje (R2):** Diseña e implementa circuitos lógicos secuenciales utilizando técnicas de diseño clásico.

---

## 🚀 1. Introducción y Limitación del Latch

El **latch** responde mientras la habilitación está activa y no en un instante definido, lo cual limita su predictibilidad en sistemas digitales complejos. La **sincronización por flanco** es la condición necesaria para que un sistema digital complejo sea predecible.

---

## ⚙️ 2. Flip-Flops Disparados por Flanco

Los flip-flops capturan su entrada únicamente en transiciones específicas de reloj (**flanco de subida** o **flanco de bajada**), contrastando con el comportamiento transparente/nivel del latch.

### 🌟 Tipos principales:
- ⚡ **Flip-flop D:** Captura el dato $D$ en el flanco activo.
- 🔀 **Flip-flop JK:** Soporta memoria, set, reset y conmutación (toggle) sin estado prohibido.
- 🔁 **Flip-flop T:** Conmuta su estado según la entrada de control en el flanco activo.
- 🔄 **Conversión entre tipos:** Transformación funcional entre flip-flops D, JK y T.

---

## 🧩 3. Entradas Asíncronas

Actúan de forma independiente a la señal de reloj para forzar un estado inmediato:

- 🔼 **Preajuste (*Preset*):** Fuerza la salida a un estado definido.
- 🔽 **Borrado (*Clear*):** Reinicia la salida a un estado definido.

---

## 📊 4. Tablas Característica y de Excitación

- **Tabla característica:** Describe el próximo estado ($Q^+$) en función de las entradas actuales y el estado presente ($Q$).
- **Tabla de excitación:** Determina qué valores deben tener las entradas para lograr una transición deseada de $Q$ hacia $Q^+$.
```[cite: 20]