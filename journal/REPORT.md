# Diario de predicciones

Sesgo aplicado al cono: 0. Las lecturas son contexto y se validan aquí hacia adelante.

## BTC

Predicciones guardadas: **22**. Puntuadas (vencidas): **38**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 20 | 25 % | 80 % |
| 72 h | 18 | 56 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 20 | 80 % |
| 72 h | 18 | 72 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 19 | 84 % |
| 72 h | 17 | 88 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 6 | -0.63 % | 50 % |
| Funding muy negativo | 72 h | 6 | +0.61 % | 67 % |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 5 | +2.94 % | 60 % |
| OI con caída fuerte en 1 d | 72 h | 5 | +1.74 % | 60 % |
| Sin lectura extrema | 24 h | 13 | -0.76 % | 46 % |
| Sin lectura extrema | 72 h | 11 | -4.63 % | 36 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## ETH

Predicciones guardadas: **22**. Puntuadas (vencidas): **38**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 20 | 25 % | 90 % |
| 72 h | 18 | 67 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 20 | 80 % |
| 72 h | 18 | 83 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 19 | 95 % |
| 72 h | 17 | 94 % |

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
| Sin lectura extrema | 24 h | 15 | -0.96 % | 40 % |
| Sin lectura extrema | 72 h | 13 | -3.50 % | 46 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## SOL

Predicciones guardadas: **22**. Puntuadas (vencidas): **38**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 20 | 35 % | 90 % |
| 72 h | 18 | 56 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 20 | 90 % |
| 72 h | 18 | 89 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 0 | — | — |
| Funding muy negativo | 72 h | 0 | — | — |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 3 | -0.51 % | 33 % |
| OI con caída fuerte en 1 d | 72 h | 3 | +1.19 % | 67 % |
| Sin lectura extrema | 24 h | 17 | -0.96 % | 47 % |
| Sin lectura extrema | 72 h | 15 | -3.63 % | 27 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.
