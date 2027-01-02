# Diario de predicciones

Sesgo aplicado al cono: 0. Las lecturas son contexto y se validan aquí hacia adelante.

## BTC

Predicciones guardadas: **42**. Puntuadas (vencidas): **79**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 40 | 32 % | 85 % |
| 72 h | 39 | 49 % | 90 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 40 | 82 % |
| 72 h | 39 | 77 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 39 | 90 % |
| 72 h | 38 | 95 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 6 | -0.63 % | 50 % |
| Funding muy negativo | 72 h | 6 | +0.61 % | 67 % |
| Funding muy positivo | 24 h | 0 | — | — |
| Funding muy positivo | 72 h | 0 | — | — |
| OI con caída fuerte en 1 d | 24 h | 6 | +2.42 % | 50 % |
| OI con caída fuerte en 1 d | 72 h | 6 | +2.00 % | 67 % |
| Sin lectura extrema | 24 h | 32 | -0.08 % | 47 % |
| Sin lectura extrema | 72 h | 31 | -1.11 % | 52 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## ETH

Predicciones guardadas: **42**. Puntuadas (vencidas): **79**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 40 | 38 % | 92 % |
| 72 h | 39 | 62 % | 90 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 40 | 82 % |
| 72 h | 39 | 82 % |

Cono implícito de opciones (SVI + Breeden-Litzenberger, medida neutral al riesgo):

| Horizonte | n | Dentro del 90 % (opciones) |
|---|---|---|
| 24 h | 39 | 92 % |
| 72 h | 38 | 92 % |

Nominal: 50 % y 90 %. Con pocas predicciones la cobertura es ruido; las predicciones diarias consecutivas se solapan a 72 h.

### Retorno posterior según la lectura

| Lectura | Horizonte | n | Retorno medio | % de subidas |
|---|---|---|---|---|
| Funding muy negativo | 24 h | 4 | +2.37 % | 75 % |
| Funding muy negativo | 72 h | 4 | +0.22 % | 25 % |
| Funding muy positivo | 24 h | 1 | +5.03 % | 100 % |
| Funding muy positivo | 72 h | 1 | -3.08 % | 0 % |
| OI con caída fuerte en 1 d | 24 h | 3 | +1.99 % | 33 % |
| OI con caída fuerte en 1 d | 72 h | 3 | +2.38 % | 100 % |
| Sin lectura extrema | 24 h | 33 | -0.24 % | 45 % |
| Sin lectura extrema | 72 h | 32 | -0.11 % | 56 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.

## SOL

Predicciones guardadas: **42**. Puntuadas (vencidas): **79**.

### Cobertura del cono

| Horizonte | n | Dentro del 50 % | Dentro del 90 % |
|---|---|---|---|
| 24 h | 40 | 40 % | 92 % |
| 72 h | 39 | 54 % | 92 % |

Cono con ensamble GARCH+HAR (se guarda en paralelo para compararlo hacia adelante):

| Horizonte | n | Dentro del 90 % (ensamble) |
|---|---|---|
| 24 h | 40 | 92 % |
| 72 h | 39 | 90 % |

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
| Sin lectura extrema | 24 h | 36 | -0.50 % | 42 % |
| Sin lectura extrema | 72 h | 35 | -1.25 % | 40 % |

Hipótesis a contrastar: tras extremos de funding y OI, el precio tiende a continuar y no a revertir.
No se saca ninguna conclusión con menos de 30 eventos independientes por fila.
