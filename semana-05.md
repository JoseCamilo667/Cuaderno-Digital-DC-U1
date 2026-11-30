
# 📘 DISEÑO DE CIRCUITOS
## 📅 Semana 5: Selección y codificación de datos

> 🎯 **Objetivo:** Comprender el funcionamiento de los circuitos de selección y codificación de datos, mediante multiplexores, demultiplexores, codificadores, decodificadores y displays de siete segmentos.

---

# 🔀 1. Multiplexor (MUX)

### 📖 Definición
Es un circuito lógico combinacional que permite seleccionar una de varias entradas y enviar la seleccionada hacia una única salida.

### ⚙️ Características
- 🔹 Tiene varias entradas y una sola salida.
- 🔹 Utiliza líneas de selección.
- 🔹 Permite seleccionar un dato a la vez.
- 🔹 Se utiliza para encaminar información.

### 🧮 Fórmula

$$N = 2^n$$

Donde:

- `N` = Número de entradas.
- `n` = Número de líneas de selección.

### 💡 Ejemplo: Multiplexor 4:1

Tiene 4 entradas, 2 líneas de selección y 1 salida.

| S1 | S0 | Salida |
|:---:|:---:|:---:|
| 0 | 0 | D0 |
| 0 | 1 | D1 |
| 1 | 0 | D2 |
| 1 | 1 | D3 |

**📝 Ejemplo práctico:**

Si S1 = 1 y S0 = 0, la salida será D2.

### 📐 Ecuación lógica

$$Y = \overline{S_1}\overline{S_0}D_0 + \overline{S_1}S_0D_1 + S_1\overline{S_0}D_2 + S_1S_0D_3$$

---

# 🔄 2. Demultiplexor (DEMUX)

### 📖 Definición
Es un circuito lógico combinacional que recibe una sola entrada y la distribuye hacia una de varias salidas, dependiendo de las líneas de selección.

### ⚙️ Características
- 🔹 Tiene una entrada principal.
- 🔹 Posee varias salidas.
- 🔹 Utiliza líneas de selección.
- 🔹 Solo una salida recibe el dato seleccionado.

### 🧮 Fórmula

$$N = 2^n$$

Donde:

- `N` = Número de salidas.
- `n` = Número de líneas de selección.

### 💡 Ejemplo: Demultiplexor 1:4

| S1 | S0 | Salida activada |
|:---:|:---:|:---:|
| 0 | 0 | Y0 |
| 0 | 1 | Y1 |
| 1 | 0 | Y2 |
| 1 | 1 | Y3 |

**📝 Ejemplo práctico:**

Si D = 1, S1 = 1 y S0 = 0, se activa la salida Y2.

### 📐 Ecuaciones lógicas

- Y0 = D · S1' · S0'
- Y1 = D · S1' · S0
- Y2 = D · S1 · S0'
- Y3 = D · S1 · S0

---

# 🔢 3. Codificador (Encoder)

### 📖 Definición
Es un circuito lógico combinacional que convierte una entrada activa entre varias entradas en un código binario de menor cantidad de bits.

### ⚙️ Características
- 🔹 Tiene varias entradas.
- 🔹 Genera una salida en código binario.
- 🔹 Reduce la cantidad de líneas necesarias para representar información.
- 🔹 Generalmente trabaja con una sola entrada activa a la vez.

### 🧮 Fórmula

$$N = 2^n$$

Donde:

- `N` = Número de entradas.
- `n` = Número de bits de salida.

### 💡 Ejemplo: Codificador 4:2

Tiene 4 entradas y 2 salidas binarias.

| Entrada activa | Salida binaria |
|:---:|:---:|
| D0 | 00 |
| D1 | 01 |
| D2 | 10 |
| D3 | 11 |

**📝 Ejemplo práctico:**

Si se activa D2, el codificador genera el código binario `10`.

---

# 🔍 4. Decodificador (Decoder)

### 📖 Definición
Es un circuito lógico combinacional que recibe un código binario y activa una salida específica según el valor recibido.

### ⚙️ Características
- 🔹 Recibe información en código binario.
- 🔹 Tiene varias salidas.
- 🔹 Activa una salida según la combinación de entrada.
- 🔹 Se utiliza para controlar displays y seleccionar dispositivos.

### 🧮 Fórmula

$$N = 2^n$$

Donde:

- `N` = Número de salidas.
- `n` = Número de bits de entrada.

### 💡 Ejemplo: Decodificador 2:4

| A1 | A0 | Salida activa |
|:---:|:---:|:---:|
| 0 | 0 | Y0 |
| 0 | 1 | Y1 |
| 1 | 0 | Y2 |
| 1 | 1 | Y3 |

**📝 Ejemplo práctico:**

Si recibe el código binario `11`, activa la salida Y3.

---

# 💡 5. Display de siete segmentos

### 📖 Definición
Es un dispositivo electrónico formado por siete segmentos LED que permiten representar números decimales del 0 al 9.

### 🔠 Identificación de segmentos

- `a` = Segmento superior.
- `b` = Segmento superior derecho.
- `c` = Segmento inferior derecho.
- `d` = Segmento inferior.
- `e` = Segmento inferior izquierdo.
- `f` = Segmento superior izquierdo.
- `g` = Segmento central.

### 🖥️ Representación gráfica

```text
       a
    -------
  f |     | b
    |  g  |
    -------
  e |     | c
    |     |
    -------
       d
```

### 📊 Tabla de encendido

La siguiente tabla corresponde a un display de **cátodo común**.

| Número | a | b | c | d | e | f | g |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 1 | 1 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| 2 | 1 | 1 | 0 | 1 | 1 | 0 | 1 |
| 3 | 1 | 1 | 1 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 5 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 6 | 1 | 0 | 1 | 1 | 1 | 1 | 1 |
| 7 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| 8 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 9 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

### ⚡ Tipos de display

**1. Cátodo común**
- Los cátodos están conectados a tierra.
- Se enciende un segmento con nivel lógico `1`.

**2. Ánodo común**
- Los ánodos están conectados a alimentación.
- Se enciende un segmento con nivel lógico `0`.

**📝 Ejemplo práctico:**

Para representar el número 7 se encienden los segmentos `a`, `b` y `c`.

---

# 🧠 6. Implementación de funciones lógicas con multiplexores

### 📖 Definición
Consiste en utilizar un multiplexor para construir una función lógica mediante la selección de entradas adecuadas.

Permite implementar funciones sin necesidad de realizar previamente una minimización algebraica.

### 💡 Ejemplo: Función de tres variables

Se desea implementar la siguiente función:

$$F(A,B,C) = \Sigma m(1,3,5,7)$$

Se utiliza un multiplexor 8:1.

**Características:**

- 🔹 Entradas de selección: A, B y C.
- 🔹 Entradas de datos: D0 hasta D7.
- 🔹 Salida: F.

### 📊 Tabla de verdad

| A | B | C | Entrada | F |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | D0 | 0 |
| 0 | 0 | 1 | D1 | 1 |
| 0 | 1 | 0 | D2 | 0 |
| 0 | 1 | 1 | D3 | 1 |
| 1 | 0 | 0 | D4 | 0 |
| 1 | 0 | 1 | D5 | 1 |
| 1 | 1 | 0 | D6 | 0 |
| 1 | 1 | 1 | D7 | 1 |

### 🔌 Conexiones del multiplexor

| Entrada | Valor |
|:---:|:---:|
| D0 | 0 |
| D1 | 1 |
| D2 | 0 |
| D3 | 1 |
| D4 | 0 |
| D5 | 1 |
| D6 | 0 |
| D7 | 1 |

### ✅ Resultado

$$F(A,B,C) = C$$

La salida del multiplexor reproduce el valor de la variable C.

---

# 📚 7. Comparación de los circuitos

| Circuito | Función principal | Entradas | Salidas |
|---|---|---|---|
| 🔀 Multiplexor | Selecciona un dato | Varias | Una |
| 🔄 Demultiplexor | Distribuye un dato | Una | Varias |
| 🔢 Codificador | Convierte a código binario | Varias | Menos |
| 🔍 Decodificador | Interpreta código binario | Menos | Varias |
| 💡 Display | Representa números | Código de entrada | 7 segmentos |

---

# 🧮 8. Fórmulas importantes para recordar

| Fórmula | Aplicación |
|---|---|
| $$N = 2^n$$ | Calcular entradas o salidas |
| $$n = \log_2(N)$$ | Calcular líneas de selección |
| $$Y = \overline{S}D_0 + SD_1$$ | Ecuación del multiplexor 2:1 |

### ✏️ Ejercicio resuelto

**Pregunta:** ¿Cuántas líneas de selección necesita un multiplexor de 16 entradas?

**Procedimiento:**

$$n = \log_2(16)$$

$$n = 4$$

**🎯 Respuesta:** Necesita 4 líneas de selección.

---

# 📝 9. Conclusión

Los circuitos de selección y codificación permiten controlar, distribuir y transformar información dentro de un sistema digital.

El multiplexor selecciona una entrada, el demultiplexor distribuye datos, el codificador genera códigos binarios y el decodificador interpreta esos códigos. Finalmente, el display de siete segmentos permite visualizar información numérica.

Estos circuitos son importantes porque facilitan la comunicación y el control de datos en los sistemas digitales.

---

# ⭐ 10. Resumen para estudiar

| Concepto | ¿Qué hace? |
|---|---|
| 🔀 MUX | Muchas entradas y una salida. |
| 🔄 DEMUX | Una entrada y muchas salidas. |
| 🔢 Codificador | Convierte entradas en código binario. |
| 🔍 Decodificador | Convierte un código en una salida específica. |
| 💡 Display | Muestra números mediante siete segmentos. |
| 🧠 MUX 8:1 | Permite implementar funciones de tres variables. |

### 🎯 Lo más importante que debes recordar

- 📌 MUX = Seleccionar.
- 📌 DEMUX = Distribuir.
- 📌 Codificador = Codificar.
- 📌 Decodificador = Interpretar.
- 📌 Display = Visualizar.
- 📌 Fórmula principal = `N = 2^n`.

---

### 📖 Fuente bibliográfica

**Sílabo de Diseño de Circuitos – Universidad Nacional de Loja (UNL).**

- Semana: 5.
- Página: 6.
- Tema: Selección y codificación de datos.

