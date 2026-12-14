# Diario de predicciones

Sesgo aplicado al cono: 0. Las lecturas son contexto y se validan aquí hacia adelante.

## BTC

Predicciones guardadas: **23**. Puntuadas (vencidas): **41**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 22 | 27 % | 82 % |
| 72 h | 19 | 58 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 22 | 82 % |
| 72 h | 19 | 74 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 21 | 86 % |
| 72 h | 18 | 89 % |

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
| Sin lectura extrema | 24 h | 15 | -0.78 % | 47 % |
| Sin lectura extrema | 72 h | 12 | -4.29 % | 33 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## ETH

Predicciones guardadas: **23**. Puntuadas (vencidas): **41**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 22 | 32 % | 91 % |
| 72 h | 19 | 68 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 22 | 82 % |
| 72 h | 19 | 84 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 21 | 95 % |
| 72 h | 18 | 94 % |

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
| Sin lectura extrema | 24 h | 17 | -0.89 % | 41 % |
| Sin lectura extrema | 72 h | 14 | -3.20 % | 50 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## SOL

Predicciones guardadas: **23**. Puntuadas (vencidas): **41**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 22 | 41 % | 91 % |
| 72 h | 19 | 53 % | 89 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 22 | 91 % |
| 72 h | 19 | 89 % |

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
| Sin lectura extrema | 24 h | 19 | -0.94 % | 42 % |
| Sin lectura extrema | 72 h | 16 | -3.69 % | 25 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.
