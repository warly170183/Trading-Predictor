# Diario de predicciones

Sesgo aplicado al cono: 0. Las lecturas son contexto y se validan aquí hacia adelante.

## BTC

Predicciones guardadas: **31**. Puntuadas (vencidas): **58**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 30 | 30 % | 87 % |
| 72 h | 28 | 54 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 30 | 87 % |
| 72 h | 28 | 75 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 29 | 90 % |
| 72 h | 27 | 93 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 6 | -0.63 % | 50 % |
| Funding muy negativo | 72 h | 6 | +0.61 % | 67 % |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 6 | +2.42 % | 50 % |
| OI con caída fuerte en 1 d | 72 h | 5 | +1.74 % | 60 % |
| Sin lectura extrema | 24 h | 22 | -0.57 % | 41 % |
| Sin lectura extrema | 72 h | 21 | -2.51 % | 43 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## ETH

Predicciones guardadas: **31**. Puntuadas (vencidas): **58**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 30 | 30 % | 90 % |
| 72 h | 28 | 54 % | 86 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 30 | 80 % |
| 72 h | 28 | 79 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 29 | 93 % |
| 72 h | 27 | 89 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 4 | +2.37 % | 75 % |
| Funding muy negativo | 72 h | 4 | +0.22 % | 25 % |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 2 | +3.00 % | 50 % |
| OI con caída fuerte en 1 d | 72 h | 2 | +2.59 % | 100 % |
| Sin lectura extrema | 24 h | 25 | -0.49 % | 40 % |
| Sin lectura extrema | 72 h | 23 | -0.88 % | 52 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## SOL

Predicciones guardadas: **31**. Puntuadas (vencidas): **58**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 30 | 40 % | 90 % |
| 72 h | 28 | 50 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 30 | 90 % |
| 72 h | 28 | 89 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 0 | — | — |
| Funding muy negativo | 72 h | 0 | — | — |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 4 | +1.51 % | 50 % |
| OI con caída fuerte en 1 d | 72 h | 4 | +2.57 % | 75 % |
| Sin lectura extrema | 24 h | 26 | -0.92 % | 35 % |
| Sin lectura extrema | 72 h | 24 | -2.02 % | 33 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.
