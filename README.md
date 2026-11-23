# Distribución de energía en el circuito SABC-B

Notebook de Jupyter que calcula la **energía específica (kWh/t) y la potencia (kW) de cada equipo** del circuito de conminución **SABC-B** a partir de los **tamaños de transferencia** entre etapas. Los equipos son el chancador primario, el molino SAG, el chancador de pebbles y el molino de bolas.

El circuito se plantea como un sistema de ecuaciones con **3 grados de libertad**: los tres tamaños de transferencia. El notebook los recorre y busca la combinación de **menor energía total**. Esa distribución de energía se verifica después en el simulador **IES** (Integrated Extraction Simulator).

Es parte de la memoria de título de Ingeniería Civil Química (Universidad Técnica Federico Santa María): *"Metodología para la evaluación de configuraciones de circuitos de conminución en etapa FEL 2B"*, desarrollada en Codelco VP–GIC.

> ⚠️ **Confidencialidad.** La celda **0b** contiene datos de estudios previos del proyecto: pruebas piloto, simulaciones de referencia y fuentes. **No son de libre distribución.** Este repositorio debe mantenerse **privado**. No publiques ni compartas los datos sin autorización de Codelco VP.

---

## Contenido

| Archivo | Qué es |
|---|---|
| `SABC-B SE Distribución Energía.ipynb` | Notebook del circuito SABC-B |
| `imagenes/circuito_SABC-B.svg` | Diagrama del circuito con la ubicación de cada variable |
| `README.md` | Este archivo |
| `.gitignore` | Archivos que no se suben (entorno, resultados, documentos) |

Al correr, el notebook genera estas salidas en la misma carpeta, que **no se suben** al repositorio:
- `Resultados SABC-B SE Distribución Energía.xlsx`
- la carpeta `graficos/`

---

## El circuito SABC-B

![Circuito SABC-B: dónde va cada variable](imagenes/circuito_SABC-B.svg)

- El **chancador primario** recibe el mineral de la mina (ROM) y alimenta al **molino SAG**.
- La descarga del SAG pasa por el **trommel** (abertura `a`):
  - el **sobretamaño** (pebbles) va al **chancador de pebbles**. Los pebbles chancados se juntan con la descarga de los hidrociclones en la alimentación de los **molinos de bolas** (no vuelven al SAG);
  - el **bajo tamaño** va al **cajón** de los hidrociclones.
- Los molinos de bolas operan en **circuito inverso**: el cajón alimenta a los **hidrociclones**, su descarga va a los molinos de bolas y la descarga de los molinos vuelve al cajón. El **rebalse** de los hidrociclones es el producto final.
- La línea punteada del diagrama marca el **circuito de bolas**. Para Bond, su alimentación nueva (`F80_B`) es la suma del bajo tamaño y los pebbles chancados, aunque en la planta entren por puntos distintos.

---

## Dónde va cada variable

En el orden en que aparecen en el circuito:

| Variable | Dónde está en el circuito | Tipo | Se obtiene de |
|---|---|---|---|
| `F80_C` | Alimentación ROM al chancador primario | Dato | Sección 3 |
| `P80_C` | Producto del chancador primario = alimentación al SAG | **Grado de libertad** | Panel |
| `Q` | Flujo de alimentación fresca (t/h) | Dato | Sección 3 |
| `X_P` | Parrilla del SAG (pebble port): tamaño máximo que sale del SAG | Dato | Sección 3 |
| `P80_S` | Descarga del SAG = alimentación al trommel | **Grado de libertad** | Panel |
| `S_RR` | Forma de la curva de descarga del SAG (no aparece en el diagrama) | Incógnita | Ec. 0 |
| `a` | Abertura del trommel | Dato | Sección 3 |
| `r` | Fracción de la descarga del SAG que sale como sobretamaño (pebbles). Flujo: `Q_P = r · Q` | Incógnita | Ec. 1 |
| `F80_P` | Sobretamaño = alimentación al chancador de pebbles | Incógnita | Ec. 2 |
| `P80_P` | Producto del chancador de pebbles: se junta con la descarga de los hidrociclones en la alimentación de los molinos de bolas | **Grado de libertad** | Panel |
| `T80` | Bajo tamaño del trommel, que va al cajón de los hidrociclones | Incógnita | Ec. 3b |
| `F80_B` | Alimentación nueva al circuito de bolas: bajo tamaño + pebbles chancados | Incógnita | Ec. 3 |
| `P80_B` | Rebalse de los hidrociclones = producto final (va a flotación) | Dato | Sección 3 |
| `W_C` | Chancador primario. Usa `CWi` | Incógnita | Ec. 4 |
| `W_S` | Molino SAG. Usa `Mia`, `K` y `F_CAL` | Incógnita | Ec. 5 |
| `W_P` | Chancador de pebbles, por tonelada de pebbles. Usa `CWi_p` | Incógnita | Ec. 6 |
| `W_B` | Molino de bolas. Usa `BWi`, `EF3` y `EF4` | Incógnita | Ec. 7 |
| `W_T` | Todo el circuito, por tonelada de alimentación fresca | Resultado | Suma de los cuatro equipos |

`P80_C` y `P80_P` se buscan dentro del rango de cada chancador (criterio de diseño ± `MARGEN_CHANCADORES`). `P80_S` es el grado de libertad clave: decide cómo se reparte la energía entre el SAG y el molino de bolas.

---

## Sistema de ecuaciones

Todos los tamaños están en µm y las energías en kWh/t. Cada ecuación es una función del notebook (sección 4): la Ec. 0 es `ec0_escala_descarga_sag`, la Ec. 1 es `ec1_fraccion_pebbles`, y así hasta la Ec. 7. La Ec. 3b es `ec_d80_bajo_tamano`.

### Granulometrías y balance de masa

La descarga del SAG es una Rosin–Rammler **truncada** en `X_P`. `RR(x)` es la fracción de la descarga que pasa bajo el tamaño `x`, con escala `S_RR` y pendiente `n`:

```math
RR(x) = 1 - \exp\!\left[-\ln 5 \left(\frac{x}{S_{RR}}\right)^{n}\right]
```

Sin tope (`X_P = None`) se usa `RR(X_P) = 1`.

**Ec. 0: escala de la descarga del SAG.** Se elige `S_RR` para que la descarga, cortada en `X_P`, tenga P80 igual a `P80_S`:

```math
\frac{RR(P_{80,S})}{RR(X_P)} = 0{,}8
```

**Ec. 1: fracción que va a pebbles.** El trommel es un harnero ideal: todo lo que es más grueso que `a` sale como sobretamaño.

```math
r = \frac{RR(X_P) - RR(a)}{RR(X_P)}
```

**Ec. 2: alimentación al chancador de pebbles.** Es el P80 del sobretamaño, que va entre `a` y `X_P`:

```math
F_{80,P} = S_{RR}\left[\frac{-\ln(1-y)}{\ln 5}\right]^{1/n}, \qquad y = RR(a) + 0{,}8\,\big[RR(X_P) - RR(a)\big]
```

**Ec. 3: alimentación nueva al circuito de bolas.** Es la mezcla del bajo tamaño y los pebbles chancados. Los pebbles chancados siguen otra Rosin–Rammler, con P80 igual a `P80_P` y pendiente `n_p`. `F80_B` se despeja numéricamente:

```math
\frac{\min\big[RR(F_{80,B}),\; RR(a)\big]}{RR(X_P)} \;+\; r\left\{1 - \exp\!\left[-\ln 5\left(\frac{F_{80,B}}{P_{80,P}}\right)^{n_p}\right]\right\} = 0{,}8
```

**Ec. 3b: T80 del SAG.** Es el D80 del bajo tamaño del trommel, igual que el tamaño de transferencia de las pruebas piloto:

```math
RR(T_{80}) = 0{,}8 \cdot RR(a) \quad\Longrightarrow\quad T_{80} = S_{RR}\left[\frac{-\ln\big(1 - 0{,}8\,RR(a)\big)}{\ln 5}\right]^{1/n}
```

Con `DEFINICION_T80_SAG = "mezcla"` (panel), el SAG se calcula hasta `F80_B` en vez de `T80`.

### Energía de cada equipo

**Ec. 4: chancador primario (Bond).**

```math
W_C = 10\,CW_i\left(\frac{1}{\sqrt{P_{80,C}}} - \frac{1}{\sqrt{F_{80,C}}}\right)
```

**Ec. 5: molino SAG (Morrell, calibrado con las pruebas piloto).**

```math
W_S = F_{CAL}\cdot K \cdot M_{ia}\cdot 4\left(T_{80}^{\,f(T_{80})} - P_{80,C}^{\,f(P_{80,C})}\right), \qquad f(x) = -\left(0{,}295 + \frac{x}{10^{6}}\right)
```

`F_CAL` se ajusta por mínimos cuadrados con las pruebas piloto de la celda 0b (sección 4b). Sin pruebas, vale 1.

**Ec. 6: chancador de pebbles (Bond).** El resultado está en kWh por tonelada de pebbles.

```math
W_P = 10\,CW_{i,p}\left(\frac{1}{\sqrt{P_{80,P}}} - \frac{1}{\sqrt{F_{80,P}}}\right)
```

**Ec. 7: molino de bolas (Bond con correcciones de Rowland).**

```math
W_B = 10\,BW_{i,ef}\left(\frac{1}{\sqrt{P_{80,B}}} - \frac{1}{\sqrt{F_{80,B}}}\right)\cdot EF_3 \cdot EF_4
```

Para la Ec. 7 se usan estos factores:

**BWi efectivo.** Con `PEBBLES_MAS_DUROS = 1`, los pebbles son 10 % más duros. Con `0`, `BWi_ef = BWi`.

```math
BW_{i,ef} = BW_i\,(1 + 0{,}10\,r)
```

**EF3 = 0,914.** Corrección por diámetro, para molinos de 3,81 m o más.

**EF4.** Corrección por sobretamaño (Rowland). Usa el Wi en kWh por tonelada corta:

```math
W_{i,c} = \frac{BW_{i,ef}}{1{,}102}, \qquad F_0 = 4000\sqrt{\frac{13}{W_{i,c}}}, \qquad R = \frac{F_{80,B}}{P_{80,B}}
```

```math
EF_4 = \begin{cases} 1 & \text{si } F_{80,B} \le F_0 \\[6pt] \dfrac{R + (W_{i,c} - 7)\,\dfrac{F_{80,B} - F_0}{F_0}}{R} & \text{si } F_{80,B} > F_0 \end{cases}
```

### Energía total y potencia

```math
W_T = W_C + W_S + r\,W_P + W_B
```

```math
P_C = W_C\,Q \qquad P_S = W_S\,Q \qquad P_P = r\,W_P\,Q \qquad P_B = W_B\,Q \qquad P_T = W_T\,Q
```

### Grados de libertad

| | Cantidad | Cuáles |
|---|---|---|
| Incógnitas | 12 | P80_C, P80_S, P80_P, S_RR, r, F80_P, F80_B, T80, W_C, W_S, W_P, W_B |
| Ecuaciones | 9 | Ec. 0, 1, 2, 3, 3b, 4, 5, 6 y 7 |
| **Grados de libertad** | **3** | **P80_C, P80_S y P80_P** |

Con `DEFINICION_T80_SAG = "mezcla"`, `T80` es igual a `F80_B` y no se necesita la Ec. 3b: quedan 11 incógnitas y 8 ecuaciones, y los grados de libertad siguen siendo 3.

Un punto se marca **Válido = No** si `F80_P > P80_C` (los pebbles serían más gruesos que la alimentación al SAG) o si `P80_P ≥ F80_P` (el chancador de pebbles no reduciría tamaño).

### Búsqueda del óptimo (sección 9)

- Busca los tres tamaños de mínima energía total. P80_C y P80_P se buscan dentro de los rangos de los chancadores. P80_S se busca dentro de la ventana operable: punto válido, T80 en la zona piloto y pebbles bajo el límite.
- Avisa si algún tamaño queda en el límite de su rango.

---

## Requisitos

- Python 3.10 o superior (desarrollado con Python 3.15).
- VS Code con las extensiones **Python** y **Jupyter**.
- Librerías: `numpy`, `pandas`, `scipy`, `matplotlib`, `openpyxl`, `pillow`, `jinja2` e `ipykernel`. La celda 1 del notebook instala las que falten.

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
2. Ajusta el **Panel de control (sección 0)**:

   | Opción | Qué hace |
   |---|---|
   | `MODO` | `0` = barrido completo (mapa) y búsqueda del óptimo · `1` = prueba manual (un punto) |
   | `DUREZA` | Caso de dureza: `"IES base"`, `"Diseño Worley"`, `"Manual"` o cualquier caso de `CASOS_DUREZA` (sección 3) |
   | `PEBBLES_MAS_DUROS` | `0` = pebbles igual de duros que el mineral · `1` = 10 % más duros en el molino de bolas |
   | `P80_C_DISENO`, `P80_S_DISENO`, `P80_P_DISENO` | Diseño de referencia para comparar |
   | `P80_C_GL`, `P80_S_GL`, `P80_P_GL` | Tu prueba (MODO 1) |
   | `P80_S_MIN`, `P80_S_MAX`, `P80_S_PUNTOS` | Rango del barrido de P80_S |
   | `P80_C_CRITERIO`, `P80_P_CRITERIO`, `MARGEN_CHANCADORES` | Rangos de los chancadores |
   | `DEFINICION_T80_SAG`, `CORRECCION_EF4`, `SENSIBILIDAD_MODELO` | Supuestos del modelo y su sensibilidad |
   | `COMPARAR_DUREZAS`, `PASO_SENSIBILIDAD` | Comparación de durezas y tabla *Cómo se mueve la energía* |
   | `NOMBRE_HOJA` | Nombre propio para la hoja del Excel (opcional) |

3. Aprieta **Run All**.

Los datos que cambian poco (casos de dureza, `n`, `n_p`, `a`, `X_P`, límites de zonas) están en la **sección 3**. Los datos de estudios previos, que son opcionales, están en la **celda 0b**.

### Qué entrega

- **En el notebook:**
  - tabla de inputs;
  - calibración del SAG;
  - resultados y gráficos (a)–(f): energía, relación SAG–bolas, potencia, chancador de pebbles, efecto de P80_C y de P80_P;
  - tabla de escenarios (al guardar cada corrida): una fila por corrida.
- **En el Excel:**
  - *Guía - Sistema de ecuaciones*;
  - *Calibración SAG*;
  - una hoja *Mapa* (MODO 0) o *Prueba* (MODO 1) por corrida;
  - *Comparación pruebas*;
  - *Escenarios*: una fila por corrida (cada mapa con su óptimo, cada prueba con su punto). Trae los P80 asumidos (`F80_C`, `P80_C`, `P80_S`, `P80_P`, `P80_B`), los P80 intermedios calculados (`F80_P`, `T80`, `F80_B`) y los otros valores asumidos (dureza, `Mia`, `BWi`, `CWi`, `F_CAL`, `K`, `n`, `n_p`, `a`, `X_P`, `Q` y los supuestos del modelo). En amarillo, lo que cambió respecto de la corrida anterior;
  - *Objetivos simulador*: el punto a simular, la distribución de energía por equipo, la sensibilidad y una columna para anotar el resultado del simulador;
  - *Comparación durezas*.
- **En `graficos/`:** las imágenes de los gráficos de cada mapa.

---

## Supuestos y limitaciones

- El trommel corta perfecto en `a` (harnero ideal), así que el flujo a pebbles queda sobrestimado (del lado conservador).
- Las pendientes de las granulometrías (`n`, `n_p`) vienen del diseño de referencia y se suponen constantes entre escenarios.
- El modelo del SAG es una adaptación del método SMC: Mia se aplica hasta el T80, en vez de hasta 750 µm. Por eso se calibra con las pruebas piloto.
- La energía es **neta, sin márgenes de diseño**. Los márgenes se aplican al dimensionar.
- La dureza entra como un caso por corrida. La variabilidad del plan minero (LOM) se evalúa en IES.
- **Zona piloto:** fuera del rango de T80 de las pruebas piloto, el modelo extrapola.
- **Alertas:** pebbles sobre el límite o P80_C fuera de la base de datos del modelo SAG de IES. Solo informan, no invalidan el resultado.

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
