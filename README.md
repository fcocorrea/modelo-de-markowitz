# Frontera eficiente de Markowitz

Calcula la **frontera eficiente** de un portafolio de inversión con el modelo de Markowitz, usando precios históricos de Yahoo Finance. Encuentra los pesos que **minimizan el riesgo** y los que **maximizan el ratio de Sharpe**, y los muestra en un gráfico junto con la frontera.

Sirve para acciones, ETF, criptomonedas o cualquier activo que tenga un nemotécnico en Yahoo Finance, y se pueden mezclar en un mismo portafolio.

## Qué hace

1. Descarga los precios de cierre de los activos con [yfinance](https://pypi.org/project/yfinance/), para un horizonte en años que tú eliges.
2. Calcula los retornos diarios, su media y la matriz de covarianza, y los anualiza multiplicando por 252 días de mercado.
3. Optimiza los pesos con SLSQP (`scipy.optimize`):
   - portafolio de **máximo ratio de Sharpe**,
   - portafolio de **mínimo riesgo**,
   - portafolios de mínimo riesgo para retornos que van desde el del portafolio de mínimo riesgo hasta el del mejor activo, que forman la frontera eficiente.
4. Aplica dos restricciones: los pesos suman 1 (100 %) y cada peso está entre 0 y 1, es decir, sin ventas en corto.
5. Entrega una tabla con los pesos de los dos portafolios clave y un gráfico de la frontera.

## Contenido

| Archivo | Descripción |
|---|---|
| `shares.py` | Código: la clase `Portfolio` (retorno, riesgo, Sharpe y beta) y la clase `EfficientFrontier` (optimización y gráficos). |
| `markowitz.md` | Explicación del modelo, de la implementación y de un ejemplo, paso a paso. |

## Requisitos

Python 3.9 o superior y estas librerías:

```bash
pip install yfinance numpy pandas statsmodels scipy matplotlib
```

## Uso

Para ejecutar el ejemplo incluido, que analiza tres acciones chilenas durante 5 años:

```bash
python shares.py
```

El ejemplo está al final de `shares.py`. Para analizar tus propios activos, edita esas líneas:

```python
my_portfolio = 'COLBUN.SN AGUAS-A.SN HABITAT.SN'   # nemotécnicos de Yahoo Finance, separados por un espacio
years = 5                                          # horizonte de análisis, en años
risk_free_rate = 0                                 # tasa libre de riesgo anual (0.02 = 2 %)

efficient_frontier = EfficientFrontier(my_portfolio, years, risk_free_rate, 100)
print(efficient_frontier.efficient_frontier_keypoints_df())
efficient_frontier.plot_efficient_portfolios()
```

Los parámetros de `EfficientFrontier` son:

| Parámetro | Significado |
|---|---|
| `my_portfolio` | Nemotécnicos de Yahoo Finance separados por un espacio. |
| `years` | Años de historia que se descargan. |
| `risk_free_rate` | Tasa libre de riesgo anual que se usa en el ratio de Sharpe. |
| `number_of_portfolios` | Cantidad de puntos que se calculan sobre la frontera. Si el optimizador no converge en alguno, ese punto se omite. |

La frontera necesita **dos o más activos**; con uno solo lanza un error. Para buscar un nemotécnico, usa el buscador de [Yahoo Finance](https://finance.yahoo.com/). Algunos ejemplos son `COLBUN.SN` (acción chilena), `AAPL` (acción de EE. UU.) y `BTC-USD` (criptomoneda).

El orden en que escribes los nemotécnicos no importa: Yahoo Finance entrega los precios ordenados alfabéticamente y las tablas de pesos siguen ese orden.

## Resultado

El programa imprime una tabla con un portafolio por fila, en porcentajes, con una columna por activo (en orden alfabético) y las columnas `Retorno`, `Riesgo` y `Optimización`. La fila `Max Sharpe` es el portafolio de máximo ratio de Sharpe y la fila `Min Riesgo` es el de mínima volatilidad. Después abre el gráfico de la frontera eficiente, donde esos dos puntos se marcan con estrellas: roja para el máximo Sharpe y verde para el mínimo riesgo. Los activos individuales aparecen como puntos azules.

Los valores dependen de la fecha en que se ejecuta, porque la ventana de años termina hoy.

## Métodos principales

**`Portfolio`**
- `portfolio_return(weights)`: retorno anualizado.
- `portfolio_risk(weights)`: volatilidad anualizada.
- `negative_sharpe_rate(weights)`: función objetivo para maximizar el Sharpe.
- `optimize(objective_function, target_return=None)`: minimiza la función objetivo con las restricciones anteriores.
- `calculate_beta(benchmark_symbol)`: beta de cada activo respecto de un benchmark, a partir de los retornos diarios emparejados por fecha.

**`EfficientFrontier`**
- `efficient_frontier_keypoints_df()`: pesos, retorno y riesgo de los portafolios de máximo Sharpe y de mínimo riesgo.
- `efficient_portfolio_df()`: tabla con todos los portafolios de la frontera.
- `plot_efficient_portfolios()`: gráfico de la frontera con los activos individuales.

## Limitaciones

- El retorno esperado es el **promedio histórico** del período elegido. El modelo es muy sensible a ese dato, por lo que los pesos cambian bastante según la ventana y los activos.
- No considera costos de transacción, impuestos ni rebalanceos.
- Solo permite posiciones largas (pesos entre 0 y 1).
- Depende de los datos de Yahoo Finance, que pueden tener huecos o cambiar.

## Más información

`markowitz.md` explica el modelo y el código con más detalle.

Este proyecto es educativo y no constituye asesoría financiera.
