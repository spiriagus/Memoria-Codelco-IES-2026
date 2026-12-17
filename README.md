# Distribución de energía en los circuitos SABC-A y SABC-B

Notebooks de Jupyter que calculan la **energía específica (kWh/t) y la potencia (kW) de cada equipo** de un circuito de conminución SABC a partir de los **tamaños de transferencia** entre etapas. Los equipos son el chancador primario, el molino SAG, el chancador de pebbles y el molino de bolas.

El proyecto considera los dos modos (SABC-A/B) y los activa según el plan minero. Los notebooks **no buscan elegir un circuito**: cada uno entrega la distribución de energía de su modo.

Hay un notebook por circuito y cada uno es **independiente**: tiene su propio panel, sus datos, su calibración y sus salidas, y no necesita al otro para correr. Los dos usan el mismo método; cambia **adónde van los pebbles chancados** y lo que eso implica en las ecuaciones:

| Circuito | Pebbles chancados | Notebook |
|---|---|---|
| **SABC-A** | Vuelven al molino SAG (carga recirculante) | `SABC-A SE Distribución Energía.ipynb` |
| **SABC-B** | Van a los molinos de bolas | `SABC-B SE Distribución Energía.ipynb` |

Cada circuito se plantea como un sistema de ecuaciones con **3 grados de libertad**: los tres tamaños de transferencia. El notebook los recorre y busca la combinación de **menor energía total**. Esa distribución de energía se verifica después en el simulador **IES** (Integrated Extraction Simulator).

Es parte de la memoria de título de Ingeniería Civil Química (Universidad Técnica Federico Santa María): *"Metodología para la evaluación de configuraciones de circuitos de conminución en etapa FEL 2B"*, desarrollada en Codelco VP–GIC.

> ⚠️ **Confidencialidad.** La celda **0b** de cada notebook contiene datos de estudios previos del proyecto: pruebas piloto, simulaciones de referencia y fuentes. **No son de libre distribución.** Este repositorio debe mantenerse **privado**. No publiques ni compartas los datos sin autorización de Codelco VP.

---

## Contenido

| Archivo | Qué es |
|---|---|
| `SABC-A SE Distribución Energía.ipynb` | Notebook del circuito SABC-A |
| `SABC-B SE Distribución Energía.ipynb` | Notebook del circuito SABC-B |
| `imagenes/circuito_SABC-A.svg` | Diagrama del SABC-A con la ubicación de cada variable |
| `imagenes/circuito_SABC-B.svg` | Diagrama del SABC-B con la ubicación de cada variable |
| `README.md` | Este archivo |
| `.gitignore` | Archivos que no se suben (entorno, resultados, documentos) |

Al correr, cada notebook genera estas salidas en la misma carpeta, que **no se suben** al repositorio:

| | SABC-A | SABC-B |
|---|---|---|
| Excel | `Resultados SABC-A SE Distribución Energía.xlsx` | `Resultados SABC-B SE Distribución Energía.xlsx` |
| Gráficos | carpeta `graficos SABC-A/` | carpeta `graficos/` |

---

## Los circuitos

### SABC-A

![Circuito SABC-A: dónde va cada variable](imagenes/circuito_SABC-A.svg)

- El **chancador primario** recibe el mineral de la mina (ROM) y alimenta al **molino SAG**.
- La descarga del SAG pasa por el **trommel** (corte efectivo `a`):
  - el **sobretamaño** (pebbles) va al **chancador de pebbles**, y los pebbles chancados **vuelven al SAG**. Forman una **carga recirculante** `R`, que se suma a la alimentación fresca;
  - el **bajo tamaño** va al **cajón** de los hidrociclones. En régimen permanente, todo el mineral fresco sale por aquí.
- Los molinos de bolas operan en **circuito inverso**, igual que en el SABC-B. El rebalse de los hidrociclones es el producto final.
- La alimentación nueva al circuito de bolas es **solo el bajo tamaño** del trommel: `F80_B = T80`.
- Se resuelve como **circuito cerrado por volumen de control**: el SAG, el trommel y el chancador de pebbles se toman como un solo bloque. Entra el mineral fresco (`P80_C`) y todo sale como bajo tamaño (`T80`). La masa se cierra con la Ec. 3b; como `P80_S` es grado de libertad, `r` queda fijo y no hay que iterar.

### SABC-B

![Circuito SABC-B: dónde va cada variable](imagenes/circuito_SABC-B.svg)

- El **chancador primario** recibe el mineral de la mina (ROM) y alimenta al **molino SAG**.
- La descarga del SAG pasa por el **trommel** (corte efectivo `a`):
  - el **sobretamaño** (pebbles) va al **chancador de pebbles**. Los pebbles chancados se juntan con la descarga de los hidrociclones en la alimentación de los **molinos de bolas** (no vuelven al SAG);
  - el **bajo tamaño** va al **cajón** de los hidrociclones.
- Los molinos de bolas operan en **circuito inverso**: el cajón alimenta a los **hidrociclones**, su descarga va a los molinos de bolas y la descarga de los molinos vuelve al cajón. El **rebalse** de los hidrociclones es el producto final.
- La línea punteada del diagrama marca el **circuito de bolas**. Para Bond, su alimentación nueva (`F80_B`) es la suma del bajo tamaño y los pebbles chancados, aunque en la planta entren por puntos distintos.

### Qué cambia entre los dos

| | SABC-A | SABC-B |
|---|---|---|
| Pebbles chancados | Vuelven al SAG | Van a los molinos de bolas |
| Flujo al chancador de pebbles | `R = r·Q / (1 − r)` (carga recirculante) | `r·Q` |
| Alimentación nueva a bolas (`F80_B`) | Solo bajo tamaño: `F80_B = T80` (fórmula cerrada) | Bajo tamaño + pebbles chancados (se despeja numéricamente) |
| Techo del T80 | `a·0,8^(1/n)`, por el trommel. Aplica también a `F80_B`, que es igual al T80 | `a·0,8^(1/n)`, por el trommel. No aplica a `F80_B`, que incluye los pebbles |
| Calibración del SAG | `F_CAL`, con las pruebas piloto SABC-A | `F_CAL_PILOTO` (pruebas SABC-A) × `FACTOR_SAG_B` |
| Datos del panel que no se usan | `PEBBLES_MAS_DUROS`, `FACTOR_PEBBLES`, `DEFINICION_T80_SAG`, `FACTOR_SAG_B`, `n_p` | — |
| Límite operativo | Carga recirculante `R/Q` | Flujo de pebbles |

---

## Dónde va cada variable

En el orden en que aparecen en el circuito. La columna **Ec.** indica la ecuación de cada notebook cuando cambia entre circuitos.

| Variable | Dónde está en el circuito | Tipo | Se obtiene de |
|---|---|---|---|
| `F80_C` | Alimentación ROM al chancador primario | Dato | Sección 3 |
| `P80_C` | Producto del chancador primario = alimentación al SAG | **Grado de libertad** | Panel |
| `Q` | Flujo de alimentación fresca (t/h) | Dato | Sección 3 |
| `X_P` | Parrilla del SAG (pebble port): tamaño máximo que sale del SAG | Dato | Sección 3 |
| `P80_S` | Descarga del SAG = alimentación al trommel | **Grado de libertad** | Panel |
| `S_RR` | Forma de la curva de descarga del SAG (no aparece en el diagrama) | Incógnita | Ec. 0 |
| `a` | Corte efectivo del trommel (d50c de los simuladores, 19 mm); la malla física es 12,7 mm | Dato | Sección 3 |
| `r` | Fracción de la descarga del SAG que sale como sobretamaño (pebbles) | Incógnita | Ec. 1 |
| `R` | **Solo SABC-A.** Carga recirculante de pebbles que vuelve al SAG (t/h) | Incógnita | Ec. 3b (A) |
| `F80_P` | Sobretamaño = alimentación al chancador de pebbles | Incógnita | Ec. 2 |
| `P80_P` | Producto del chancador de pebbles. **A:** vuelve al SAG · **B:** va a los molinos de bolas | **Grado de libertad** | Panel |
| `T80` | Bajo tamaño del trommel, que va al cajón de los hidrociclones | Incógnita | Ec. 3 (A) · Ec. 3b (B) |
| `F80_B` | Alimentación nueva al circuito de bolas. **A:** igual a `T80` · **B:** bajo tamaño + pebbles chancados | Incógnita | Ec. 3 |
| `P80_B` | Rebalse de los hidrociclones = producto final (va a flotación) | Dato | Sección 3 |
| `W_C` | Chancador primario. Usa `CWi` | Incógnita | Ec. 4 |
| `W_S` | Molino SAG. Usa `Mia`, `K` y `F_CAL` | Incógnita | Ec. 5 |
| `W_P` | Chancador de pebbles, por tonelada de pebbles. Usa `CWi_p` | Incógnita | Ec. 6 |
| `W_B` | Molino de bolas. Usa `BWi`, `EF3` y `EF4` | Incógnita | Ec. 7 |
| `W_T` | Todo el circuito, por tonelada de alimentación fresca | Resultado | Suma de los cuatro equipos |

`P80_C` y `P80_P` se buscan dentro del rango de cada chancador (`P80_C_RANGO` y `P80_P_RANGO`: los de las memorias de cálculo). `P80_S` es el grado de libertad clave: decide cómo se reparte la energía entre el SAG y el molino de bolas.

---

## Sistema de ecuaciones

Todos los tamaños están en µm y las energías en kWh/t. Cada ecuación es una función del notebook (sección 4): la Ec. 0 es `ec0_escala_descarga_sag`, la Ec. 1 es `ec1_fraccion_pebbles`, y así hasta la Ec. 7. Las Ec. 0, 1, 2, 4, 5, 6 y 7 son iguales en los dos circuitos; la Ec. 3, la Ec. 3b y la energía total cambian.

### Granulometrías y balance de masa (común)

La descarga del SAG es una Rosin–Rammler **truncada** en `X_P`. `RR(x)` es la fracción de la descarga que pasa bajo el tamaño `x`, con escala `S_RR` y pendiente `n`:

```math
RR(x) = 1 - \exp\!\left[-\ln 5 \left(\frac{x}{S_{RR}}\right)^{n}\right]
```

Sin tope (`X_P = None`) se usa `RR(X_P) = 1`.

**Ec. 0: escala de la descarga del SAG.** Se elige `S_RR` para que la descarga, cortada en `X_P`, tenga P80 igual a `P80_S`:

```math
\frac{RR(P_{80,S})}{RR(X_P)} = 0{,}8
```

**Ec. 1: fracción que va a pebbles.** El trommel es un harnero ideal: todo lo que es más grueso que `a` sale como sobretamaño. `a` es el corte efectivo: el d50c = 19 mm con que JKSimMet e IES representan el trommel.

```math
r = \frac{RR(X_P) - RR(a)}{RR(X_P)}
```

**Ec. 2: alimentación al chancador de pebbles.** Es el P80 del sobretamaño, que va entre `a` y `X_P`:

```math
F_{80,P} = S_{RR}\left[\frac{-\ln(1-y)}{\ln 5}\right]^{1/n}, \qquad y = RR(a) + 0{,}8\,\big[RR(X_P) - RR(a)\big]
```

### Ec. 3 y 3b en el SABC-A

**Ec. 3: T80 del SAG = alimentación nueva a bolas.** Es el D80 del bajo tamaño del trommel. Se obtiene con una fórmula cerrada, sin bisección:

```math
F_{80,B} = T_{80} = S_{RR}\left[\frac{-\ln\big(1 - 0{,}8\,RR(a)\big)}{\ln 5}\right]^{1/n}
```

Como el bajo tamaño no puede ser más grueso que `a`, el trommel pone un techo al T80: `T80 ≤ a·0,8^(1/n)`.

**Ec. 3b: carga recirculante.** En régimen permanente todo el mineral fresco sale como bajo tamaño, $(1 - r)(Q + R) = Q$, así que:

```math
R = \frac{r\,Q}{1 - r}, \qquad Q_{SAG} = Q + R
```

### Ec. 3 y 3b en el SABC-B

**Ec. 3: alimentación nueva al circuito de bolas.** Es la mezcla del bajo tamaño y los pebbles chancados. Los pebbles chancados siguen otra Rosin–Rammler, con P80 igual a `P80_P` y pendiente `n_p`. `F80_B` se despeja numéricamente:

```math
\frac{\min\big[RR(F_{80,B}),\; RR(a)\big]}{RR(X_P)} \;+\; r\left\{1 - \exp\!\left[-\ln 5\left(\frac{F_{80,B}}{P_{80,P}}\right)^{n_p}\right]\right\} = 0{,}8
```

**Ec. 3b: T80 del SAG.** Es el D80 del bajo tamaño del trommel, igual que el tamaño de transferencia de las pruebas piloto:

```math
RR(T_{80}) = 0{,}8 \cdot RR(a) \quad\Longrightarrow\quad T_{80} = S_{RR}\left[\frac{-\ln\big(1 - 0{,}8\,RR(a)\big)}{\ln 5}\right]^{1/n}
```

Con `DEFINICION_T80_SAG = "mezcla"` (panel), el SAG se calcula hasta `F80_B` en vez de `T80`.

### Energía de cada equipo (común)

**Ec. 4: chancador primario (Bond).**

```math
W_C = 10\,CW_i\left(\frac{1}{\sqrt{P_{80,C}}} - \frac{1}{\sqrt{F_{80,C}}}\right)
```

**Ec. 5: molino SAG (Morrell, calibrado con las pruebas piloto).** Por tonelada de alimentación fresca, igual que el CEE de las pruebas piloto.

```math
W_S = F_{CAL}\cdot K \cdot M_{ia}\cdot 4\left(T_{80}^{\,f(T_{80})} - P_{80,C}^{\,f(P_{80,C})}\right), \qquad f(x) = -\left(0{,}295 + \frac{x}{10^{6}}\right)
```

`F_CAL` se ajusta por mínimos cuadrados con las pruebas piloto de la celda 0b (sección 4b). Sin pruebas, vale 1.

- **Qué pruebas calibran** (`CALIBRACION_PILOTO`): las del circuito SABC-A y alteración PF (13 de 21). Según el balance de masa, en 20 pruebas los pebbles vuelven al SAG (SABC-A) y solo en C1-12 se retiran (SABC-B).
- **SABC-A:** la carga recirculante queda dentro de `F_CAL`, porque esas pruebas se hicieron con los pebbles volviendo al SAG.
- **SABC-B:** `F_CAL = F_CAL_PILOTO × FACTOR_SAG_B`. `FACTOR_SAG_B` (panel) lleva la energía del SAG de SABC-A a SABC-B; vale 0,95, el estándar que usan Worley (MdC Molienda Primaria) y Empírica.
- **`K` se cancela con `F_CAL`:** si cambia `K`, `F_CAL` se reajusta y el producto queda igual. `K` no distingue un circuito del otro.

**Ec. 6: chancador de pebbles (Bond).** El resultado está en kWh por tonelada de pebbles.

```math
W_P = 10\,CW_{i,p}\left(\frac{1}{\sqrt{P_{80,P}}} - \frac{1}{\sqrt{F_{80,P}}}\right)
```

**Ec. 7: molino de bolas (Bond con correcciones de Rowland).**

```math
W_B = 10\,BW_{i,ef}\left(\frac{1}{\sqrt{P_{80,B}}} - \frac{1}{\sqrt{F_{80,B}}}\right)\cdot EF_3 \cdot EF_4
```

Para la Ec. 7 se usan estos factores:

**BWi efectivo (solo SABC-B).** Con `PEBBLES_MAS_DUROS = 1`, los pebbles son 10 % más duros. Con `0`, `BWi_ef = BWi`. En el SABC-A los pebbles no llegan a bolas, así que siempre `BWi_ef = BWi`.

```math
BW_{i,ef} = BW_i\,(1 + 0{,}10\,r)
```

**EF3 = 0,914.** Corrección por diámetro, para molinos de 3,81 m o más.

**EF4.** Corrección por sobretamaño (Rowland). Usa el Wi en kWh por tonelada corta:

```math
W_{i,c} = \frac{BW_{i,ef}}{1{,}102}, \qquad F_0 = 4000\sqrt{\frac{13}{W_{i,c}}}, \qquad R_r = \frac{F_{80,B}}{P_{80,B}}
```

```math
EF_4 = \begin{cases} 1 & \text{si } F_{80,B} \le F_0 \\[6pt] \dfrac{R_r + (W_{i,c} - 7)\,\dfrac{F_{80,B} - F_0}{F_0}}{R_r} & \text{si } F_{80,B} > F_0 \end{cases}
```

($R_r$ es la razón de reducción de Rowland; no confundir con la carga recirculante `R` del SABC-A.)

### Energía total y potencia

| | SABC-A | SABC-B |
|---|---|---|
| Energía total (kWh/t de alimentación fresca) | $W_T = W_C + W_S + \dfrac{R}{Q}\,W_P + W_B$ | $W_T = W_C + W_S + r\,W_P + W_B$ |
| Potencia del chancador de pebbles | $P_P = W_P\,R$ | $P_P = r\,W_P\,Q$ |

En los dos: $P_C = W_C\,Q$, $P_S = W_S\,Q$, $P_B = W_B\,Q$ y $P_T = W_T\,Q$.

### Grados de libertad

| | SABC-A | SABC-B |
|---|---|---|
| Incógnitas | 12: P80_C, P80_S, P80_P, S_RR, r, R, F80_P, T80 (= F80_B), W_C, W_S, W_P, W_B | 12: P80_C, P80_S, P80_P, S_RR, r, F80_P, F80_B, T80, W_C, W_S, W_P, W_B |
| Ecuaciones | 9: Ec. 0, 1, 2, 3, 3b, 4, 5, 6 y 7 | 9: Ec. 0, 1, 2, 3, 3b, 4, 5, 6 y 7 |
| **Grados de libertad** | **3: P80_C, P80_S y P80_P** | **3: P80_C, P80_S y P80_P** |

En el SABC-B, con `DEFINICION_T80_SAG = "mezcla"`, `T80` es igual a `F80_B` y no se necesita la Ec. 3b: quedan 11 incógnitas y 8 ecuaciones, y los grados de libertad siguen siendo 3.

Un punto se marca **Válido = No** si `F80_P > P80_C` (los pebbles serían más gruesos que la alimentación al SAG) o si `P80_P ≥ F80_P` (el chancador de pebbles no reduciría tamaño).

### Búsqueda del óptimo (sección 9)

- Busca los tres tamaños de mínima energía total. P80_C y P80_P se buscan dentro de los rangos de los chancadores. P80_S se busca dentro de la ventana operable: punto válido, T80 en la zona piloto, pebbles bajo el límite (en el SABC-A, carga recirculante `R/Q` ≤ `R_MAX_IES`) y, si `LIMITAR_POTENCIA = 1`, potencia bajo la disponible.
- Avisa si algún tamaño queda en el límite de su rango.
- En el SABC-A, `P80_P` solo cambia `W_P`, así que su óptimo queda siempre en el límite superior del rango. Es una consecuencia del modelo, no una recomendación.

---

## Requisitos

- Python 3.10 o superior (desarrollado con Python 3.15).
- VS Code con las extensiones **Python** y **Jupyter**.
- Librerías: `numpy`, `pandas`, `scipy`, `matplotlib`, `openpyxl`, `pillow`, `jinja2` e `ipykernel`. La celda 1 de cada notebook instala las que falten.

## Instalación (Windows)

```bash
git clone https://github.com/spiriagus/Memoria-Codelco-IES-2026.git
cd Memoria-Codelco-IES-2026
python -m venv .venv
.venv\Scripts\python.exe -m pip install ipykernel numpy pandas scipy matplotlib openpyxl pillow jinja2
```

Después abre la **carpeta** en VS Code (Archivo → Abrir carpeta), abre el notebook y elige el kernel **.venv**, arriba a la derecha.

---

## Uso

1. **Cierra el Excel de resultados** si está abierto.
2. Ajusta el **Panel de control (sección 0)**. Tiene **todos los datos de un solo número en una sola celda**, con la misma lista en los dos notebooks; cada dato dice si es obligatorio, opcional, informativo o si no se usa en el SABC-A. Justo debajo, un cuadro muestra qué falta; si falta algo obligatorio, el notebook se detiene ahí. Lo principal:

   | Opción | Qué hace |
   |---|---|
   | `MODO` | `0` = barrido completo (mapa) y búsqueda del óptimo · `1` = prueba manual (un punto) |
   | `DUREZA_MINERAL` | La dureza del mineral, que se escribe en cada estudio (Mia, o Axb y SG; BWi; SPI opcional). Es obligatoria. Los valores de los informes están en un cuadro antes del panel |
   | `PEBBLES_MAS_DUROS` | **Solo SABC-B.** `0` = pebbles igual de duros que el mineral · `1` = 10 % más duros en el molino de bolas |
   | `Q`, `F80_C`, `P80_B`, `a`, `X_P`, `n`, `POTENCIA_DISPONIBLE`… | Datos de la planta. **Los actuales son de RT: para otra planta se cambian todos** |
   | `P80_C_DISENO`, `P80_S_DISENO`, `P80_P_DISENO` | Diseño de referencia para comparar |
   | `P80_C_GL`, `P80_S_GL`, `P80_P_GL` | Tu prueba (MODO 1) |
   | `P80_S_MIN`, `P80_S_MAX`, `P80_S_PUNTOS` | Rango del barrido de P80_S |
   | `P80_C_RANGO`, `P80_P_RANGO` | Rangos de los chancadores según los documentos (`None` = criterio ± `MARGEN_CHANCADORES`) |
   | `DEFINICION_T80_SAG` | **Solo SABC-B.** Supuesto sobre hasta dónde se calcula el SAG |
   | `FACTOR_SAG_B` | **Solo SABC-B.** Lleva la energía del SAG de SABC-A a SABC-B (`0.95` por defecto) |
   | `LIMITAR_POTENCIA` | `1` = el óptimo se busca solo con potencia ≤ disponible · `0` = solo avisa |
   | `CORRECCION_EF4`, `SENSIBILIDAD_MODELO` | Supuestos del modelo y su sensibilidad |
   | `COMPARAR_DUREZAS`, `PASO_SENSIBILIDAD` | Comparación de durezas y tabla *Cómo se mueve la energía* |
   | `NOMBRE_HOJA` | Nombre propio para la hoja del Excel (opcional) |

3. Aprieta **Run All**.

**Ojo con el BWi:** el modelo de bloques lo trae en kWh por tonelada corta; escríbelo en `BWi_tc` y se convierte solo. Los casos `LOM …` traen la dureza del plan minero por período. Las tablas largas (pruebas piloto, ensayos SMC, simulaciones de referencia, durezas de los informes) son opcionales y están en la **celda 0b**; ahí se elige también qué pruebas calibran `F_CAL` (`CALIBRACION_PILOTO`).

### Qué entrega

- **En el notebook:**
  - tabla de inputs;
  - calibración del SAG y comparación de los pebbles del piloto con los del modelo;
  - validación con las simulaciones JKSimMet e IES (sección 4c);
  - resultados y gráficos: energía, relación SAG–bolas, potencia, chancador de pebbles, efecto de P80_C y de P80_P. El SABC-A muestra además la carga recirculante en el gráfico (d) y agrega la calibración del SAG (g) y un mapa de colores de la energía total (h); el SABC-B llega hasta (f);
  - tabla de escenarios (al guardar cada corrida): una fila por corrida.
- **En el Excel:**
  - *Guía - Sistema de ecuaciones*;
  - *Calibración SAG*;
  - una hoja *Mapa* (MODO 0) o *Prueba* (MODO 1) por corrida;
  - *Comparación pruebas*;
  - *Escenarios*: una fila por corrida (cada mapa con su óptimo, cada prueba con su punto). Trae los P80 asumidos (`F80_C`, `P80_C`, `P80_S`, `P80_P`, `P80_B`), los P80 intermedios calculados (`F80_P`, `T80`, `F80_B`), la energía de cada equipo (kWh/t, total y % del SAG y de las bolas) y los otros valores asumidos (dureza, `Mia`, `BWi`, `CWi`, `F_CAL`, `K`, `n`, `n_p`, `a`, `X_P`, `Q` y los supuestos del modelo). En amarillo, lo que cambió respecto de la corrida anterior;
  - *Objetivos simulador*: el punto a simular, la distribución de energía por equipo, la sensibilidad y una columna para anotar el resultado del simulador;
  - *Comparación durezas*.
- **En la carpeta de gráficos** (`graficos SABC-A/` o `graficos/`): las imágenes de los gráficos de cada mapa.

---

## Supuestos y limitaciones

**Comunes a los dos circuitos:**

- El trommel corta perfecto en `a` (harnero ideal). **`a` = 19 mm es el d50c de JKSimMet FEL 3 e IES; la malla del proyecto es 12,7 mm** (el criterio de diseño admite 12–20 mm). Con 19 mm el modelo reproduce los simuladores; con 12,7 mm no. Falta que el proyecto confirme el corte.
- `n` se ajusta en cada notebook para que el modelo reproduzca el T80 y los pebbles de las simulaciones de su circuito (0,34 en el SABC-A y 0,31 en el SABC-B; sección 4c) y se supone constante. Frente al piloto no es constante (sección 4b). F80_P queda ~25 % más grueso que en los simuladores, con poco efecto en la energía.
- `F_CAL` se calibra con la alteración PF. Para otra alteración cambia; la sección 9 muestra el resultado con todas.
- El modelo del SAG es una adaptación del método SMC: Mia se aplica hasta el T80, en vez de hasta 750 µm. Por eso se calibra con las pruebas piloto.
- La energía es **neta, sin márgenes de diseño**. Los márgenes se aplican al dimensionar.
- La dureza entra como un caso por corrida. La variabilidad del plan minero (LOM) se evalúa en IES.
- **Zona piloto:** fuera del rango de T80 de las pruebas piloto, el modelo extrapola.
- **Alertas:** pebbles sobre el límite, P80_C fuera de la base de datos del modelo SAG de IES o potencia sobre la disponible (SAG 25,2 MW · bolas 41,8 MW). Solo informan, no invalidan el resultado.
- **CWi:** no es de laboratorio. Si no se escribe en el panel, `CWi` y `CWi_p` se estiman con el Mic de los ensayos SMC (correlación Mic–DWi y ecuación de chancado de Morrell). Sin esos ensayos se usa el criterio de diseño (en RT, 14,79 kWh/t: el BWi de diseño).
- **Mia** por correlación solo es confiable con Axb entre 48 y 62.

**Propios del SABC-A:**

- El error del harnero ideal se amplifica, porque `R = r·Q/(1 − r)` crece más rápido que `r`.
- El modelo no ve que el SAG también muele los pebbles chancados que vuelven: eso queda dentro de `F_CAL`. Por lo mismo, `P80_P` no cambia `W_S`, aunque en la planta pebbles chancados más finos aumentan la capacidad del SAG.
- La descarga del SAG usa la misma pendiente `n` que el SABC-B; falta confirmar si la carga recirculante cambia la forma de la curva.
- Los valores de diseño del panel (`_DISENO`) son los del SABC-A de JKSimMet FEL 3.

**Propios del SABC-B:**

- La calibración del SAG viene de pruebas SABC-A; `FACTOR_SAG_B` = 0,95 la lleva al SABC-B y reproduce la potencia de JKSimMet FEL 3 (−0,6 %). El par piloto C1-10 / C1-12 da 0,83, pero no es concluyente.
- La mínima energía cae en el borde fino de la zona piloto y pide más SAG que el disponible. Revisa en la sección 9 el caso *Con límite de potencia disponible*.

---

## Referencias

- Bond, F. C. (1961). Crushing and grinding calculations. *British Chemical Engineering*, 6, 378–385 y 543–548.
- Morrell, S. (2004a). Predicting the specific energy of autogenous and semi-autogenous mills from small diameter drill core samples. *Minerals Engineering*, 17(3), 447–451. https://doi.org/10.1016/j.mineng.2003.10.019
- Morrell, S. (2004b). An alternative energy–size relationship to that proposed by Bond for the design and optimisation of grinding circuits. *International Journal of Mineral Processing*, 74, 133–141. https://doi.org/10.1016/j.minpro.2003.10.002
- Morrell, S. (2009). Predicting the overall specific energy requirement of crushing, high pressure grinding roll and tumbling mill circuits. *Minerals Engineering*, 22(6), 544–549. https://doi.org/10.1016/j.mineng.2009.01.005
- Rowland, C. A. (2006). Bond's method for selection of ball mills. En S. K. Kawatra (Ed.), *Advances in Comminution* (pp. 385–397). SME. ISBN 978-0-87335-246-8.

---

## Autoría

- **Autor:** Gustavo Castillo, Ingeniería Civil Química, Universidad Técnica Federico Santa María.
- **Profesora guía:** Constanza Cruz, Universidad Técnica Federico Santa María.
- **Co-referente:** Franklin Cortés, Codelco VP–GIC.

## Licencia

[Por definir]. Mientras tanto: todos los derechos reservados, de uso académico e interno.
