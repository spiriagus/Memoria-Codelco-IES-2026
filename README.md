# Distribución de energía en circuitos de conminución SABC

Notebooks de Jupyter que calculan la **energía específica (kWh/t) de cada equipo** de un circuito de conminución a partir de los **tamaños de transferencia** entre equipos. Los equipos son el chancador primario, el molino SAG, el chancador de pebbles y el molino de bolas. Cada circuito se plantea como un sistema de ecuaciones; sus grados de libertad son los tamaños de transferencia, y el notebook los recorre para encontrar el reparto de energía de menor consumo total.

Es parte de la memoria de título de Ingeniería Civil Química (Universidad Técnica Federico Santa María): *"Metodología para la evaluación de configuraciones de circuitos de conminución en etapa FEL 2B"*, desarrollada en Codelco VP–GIC. La distribución de energía que entregan los notebooks se verifica después en el simulador **IES** (Integrated Extraction Simulator).

> ⚠️ **Confidencialidad.** Los datos de entrada (pruebas piloto, parámetros de diseño y referencias a documentos del proyecto) provienen de documentos internos y **no son de libre distribución**. Este repositorio debe mantenerse **privado**. No publiques ni compartas los datos sin autorización de Codelco VP.

---

## Contenido

| Archivo | Circuito | Grados de libertad |
|---|---|---|
| `SABC-B SE Distribución Energía.ipynb` | **SABC-B**: los pebbles chancados van al molino de bolas | 3: P80_C, P80_S, P80_P |
| `[nombre del notebook SABC-A].ipynb` | **SABC-A**: los pebbles chancados vuelven al SAG | 3: P80_C, P80_S, P80_P |
| `[nombre del notebook SAB abierto].ipynb` | **SAB abierto**: toda la descarga del SAG va a bolas *(exploratorio, fuera de la memoria)* | 2 |
| `[nombre del notebook SAB recirculación].ipynb` | **SAB con recirculación**: los pebbles vuelven al SAG sin chancar *(exploratorio, fuera de la memoria)* | 2 |
| `README.md` | Este archivo | – |
| `.gitignore` | Archivos que no se suben (entorno, resultados, documentos) | – |

Los notebooks generan sus resultados en la misma carpeta, y estos **no se suben** al repositorio:

- `Resultados … .xlsx`: guía, calibración del SAG, mapas y pruebas.
- `graficos/`: una subcarpeta por mapa, con las imágenes de los gráficos.

---

## Método

### Variables principales

| Variable | Significado |
|---|---|
| `P80_C` | Producto del chancador primario (= alimentación al SAG) |
| `P80_S` | Descarga del SAG, **el grado de libertad clave** |
| `P80_P` | Producto del chancador de pebbles |
| `F80_B` = T80 | Alimentación al molino de bolas (tamaño de transferencia) |
| `r` | Fracción de la descarga del SAG que va a pebbles |
| `W_C`, `W_S`, `W_P`, `W_B` | Energía específica del chancador primario, SAG, chancador de pebbles y bolas (kWh/t) |

### Balance de masa y granulometrías
- La descarga del SAG es una **Rosin–Rammler truncada** en la abertura del pebble port (`X_P`).
- El trommel es un **harnero ideal** que corta en la abertura `a`.
- La alimentación a bolas es la mezcla del bajo tamaño del trommel y el producto del chancador de pebbles. Su F80 se resuelve numéricamente.

### Energía por equipo

**Chancadores (Bond):**

$$W = 10 \, W_i \left( \frac{1}{\sqrt{P_{80}}} - \frac{1}{\sqrt{F_{80}}} \right)$$

**Molino SAG (Morrell, calibrado con pruebas piloto):**

$$W_S = F_{CAL} \cdot K \cdot M_{ia} \cdot 4 \left( T_{80}^{\,f(T_{80})} - P_{80,C}^{\,f(P_{80,C})} \right), \qquad f(x) = -\left(0{,}295 + \frac{x}{10^6}\right)$$

`F_CAL` se ajusta en cada corrida con las pruebas piloto, por mínimos cuadrados (sección 4b del notebook).

**Molino de bolas (Bond con correcciones de Rowland):**

$$W_B = 10 \, BW_i \left( \frac{1}{\sqrt{P_{80,B}}} - \frac{1}{\sqrt{F_{80,B}}} \right) \cdot EF_3 \cdot EF_4$$

- **EF3 = 0,914:** corrección por diámetro, para molinos de 3,81 m o más.
- **EF4:** corrección por sobretamaño, que se aplica cuando F80_B supera F0. Usa el Wi en kWh por tonelada corta (`BWi / 1,102`):

$$F_0 = 4000\sqrt{\frac{13}{W_{i,corta}}}, \qquad EF_4 = \frac{R + (W_{i,corta} - 7)\,\dfrac{F_{80,B} - F_0}{F_0}}{R}, \qquad R = \frac{F_{80,B}}{P_{80,B}}$$

**Energía total (por tonelada de alimentación fresca):**

$$W_T = W_C + W_S + r \cdot W_P + W_B$$

### Búsqueda del mínimo
El notebook recorre los tamaños de transferencia y marca los **mínimos locales de W_T**. El mínimo aparece donde la alimentación a bolas llega a F0 de Rowland. Ese resultado se valida después en IES.

---

## Requisitos

- Python 3.10 o superior (desarrollado con Python 3.15).
- VS Code con las extensiones **Python** y **Jupyter**.
- Librerías: `numpy`, `pandas`, `scipy`, `matplotlib`, `openpyxl`, `pillow`, `jinja2` e `ipykernel`. La primera celda de cada notebook instala las que falten.

## Instalación (Windows)

```bash
git clone [URL del repositorio]
cd [carpeta del repositorio]
python -m venv .venv
.venv\Scripts\python.exe -m pip install ipykernel numpy pandas scipy matplotlib openpyxl pillow jinja2
```

Después abre la **carpeta** en VS Code (Archivo → Abrir carpeta), abre el notebook y elige el kernel **.venv**, arriba a la derecha.

## Uso

1. **Cierra el Excel de resultados** si está abierto.
2. En el **Panel de control (sección 0)**, elige:
   - `MODO`: `0` hace el barrido completo (mapa) y `1` una prueba manual (un punto).
   - `DUREZA`: el caso de dureza del mineral. `"IES base"` es el mismo caso del flowsheet IES, y es el valor por defecto.
   - `PEBBLES_MAS_DUROS`: `0` deja los pebbles igual de duros que el mineral; `1` los hace 10 % más duros en el molino de bolas.
   - Los valores de diseño, los grados de libertad y los rangos del barrido.
3. Aprieta **Run All**.
4. Revisa los resultados en el notebook, en el Excel y en la carpeta `graficos/`.

Los datos del mineral y del proyecto que cambian poco (casos de dureza, `n`, `n_p`, `a`, `X_P`) están en la **sección 3**.

---

## Supuestos y limitaciones

- El trommel corta perfecto en `a` (harnero ideal), así que el flujo a pebbles queda sobrestimado (del lado conservador).
- Las pendientes de las granulometrías (`n`, `n_p`) vienen del diseño de referencia y se suponen constantes entre escenarios.
- El modelo del SAG es una adaptación del método SMC: Mia se aplica hasta el T80, en vez de hasta 750 µm. Por eso se calibra con las pruebas piloto. El modelo es menos sensible al T80 que el piloto.
- La energía es **neta, sin márgenes de diseño**. Los márgenes se aplican al dimensionar.
- La dureza entra como un caso por corrida. La variabilidad del plan minero (LOM) se evalúa en IES.
- **Zona piloto:** fuera del rango de T80 de las pruebas piloto, el modelo extrapola.
- **Alertas:** pebbles sobre 25 % o P80_C fuera del rango de la base de datos del modelo SAG de IES. Solo informan, no invalidan el resultado.

---

## Referencias

- Bond, F. C. (1961). Crushing and grinding calculations. *British Chemical Engineering*, 6, 378–385 y 543–548.
- Morrell, S. (2004a). Predicting the specific energy of autogenous and semi-autogenous mills from small diameter drill core samples. *Minerals Engineering*, 17(3), 447–451. https://doi.org/10.1016/j.mineng.2003.10.019
- Morrell, S. (2004b). An alternative energy–size relationship to that proposed by Bond for the design and optimisation of grinding circuits. *International Journal of Mineral Processing*, 74, 133–141. https://doi.org/10.1016/j.minpro.2003.10.002
- Morrell, S. (2009). Predicting the overall specific energy requirement of crushing, high pressure grinding roll and tumbling mill circuits. *Minerals Engineering*, 22(6), 544–549. https://doi.org/10.1016/j.mineng.2009.01.005
- Rowland, C. A. (2006). Bond's method for selection of ball mills. En S. K. Kawatra (Ed.), *Advances in Comminution* (pp. 385–397). SME. ISBN 978-0-87335-246-8.
- Gong et al. (2018). [Título]. *Physicochemical Problems of Mineral Processing*, 54(4), 1245–1252. https://doi.org/10.5277/ppmp18177

---

## Autoría

- **Autora:** [Nombre y apellido], Ingeniería Civil Química, Universidad Técnica Federico Santa María.
- **Profesora guía:** [nombre].
- **Co-referente:** [nombre], Codelco VP–GIC.

## Licencia

[Por definir]. Mientras tanto: todos los derechos reservados, de uso académico e interno.
