# Diario de predicciones

Sesgo aplicado al cono: 0. Las lecturas son contexto y se validan aquí hacia adelante.

## BTC

Predicciones guardadas: **18**. Puntuadas (vencidas): **32**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 17 | 24 % | 76 % |
| 72 h | 15 | 47 % | 87 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 17 | 76 % |
| 72 h | 15 | 67 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 16 | 81 % |
| 72 h | 14 | 86 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 6 | -0.63 % | 50 % |
| Funding muy negativo | 72 h | 5 | +0.48 % | 60 % |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 4 | +4.01 % | 75 % |
| OI con caída fuerte en 1 d | 72 h | 3 | +3.06 % | 67 % |
| Sin lectura extrema | 24 h | 11 | -1.06 % | 45 % |
| Sin lectura extrema | 72 h | 10 | -4.95 % | 40 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## ETH

Predicciones guardadas: **18**. Puntuadas (vencidas): **32**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 17 | 24 % | 88 % |
| 72 h | 15 | 60 % | 87 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 17 | 76 % |
| 72 h | 15 | 80 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 16 | 94 % |
| 72 h | 14 | 93 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 4 | +2.37 % | 75 % |
| Funding muy negativo | 72 h | 3 | +0.48 % | 33 % |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 2 | +3.00 % | 50 % |
| OI con caída fuerte en 1 d | 72 h | 2 | +2.59 % | 100 % |
| Sin lectura extrema | 24 h | 12 | -1.51 % | 33 % |
| Sin lectura extrema | 72 h | 11 | -4.30 % | 36 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## SOL

Predicciones guardadas: **18**. Puntuadas (vencidas): **32**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 17 | 35 % | 88 % |
| 72 h | 15 | 60 % | 87 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 17 | 88 % |
| 72 h | 15 | 87 % |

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
| Sin lectura extrema | 24 h | 14 | -0.95 % | 50 % |
| Sin lectura extrema | 72 h | 12 | -3.66 % | 33 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.
