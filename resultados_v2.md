# Resultados v2

## Configuración
- N_BINS = 20
- N_ACCIONES = 5 → [-2, -1, 0, 1, 2]
- num_episodios = 2000
- ALPHA = 0.1
- EPSILON = 0.25
- GAMMA = 0.9

## Retorno medio últimos 100 episodios (episodio 1999)

| Algoritmo | Retorno medio |
|---|---|
| Q-Learning | -938.92 |
| SARSA | -916.11 |
| Monte Carlo | -303.59 |

## Comparativa v1 vs v2

| Algoritmo | v1 (10 bins, 500 ep) | v2 (20 bins, 2000 ep) | Mejora |
|---|---|---|---|
| Q-Learning | -997.86 | -938.92 | +59 |
| SARSA | -999.45 | -916.11 | +83 |
| Monte Carlo | -596.06 | -303.59 | +292 |

## Experimento de ruido (p=0.05, política greedy, 100 episodios)

| Algoritmo | Retorno medio | Desviación |
|---|---|---|
| Q-Learning | -877.69 | ± 545.43 |
| SARSA | -806.62 | ± 478.36 |
| Monte Carlo | -216.84 | ± 145.47 |

## Observaciones
- Monte Carlo mejora drásticamente con más bins y episodios
- Q-Learning y SARSA mejoran poco — necesitan más episodios o ajuste de hiperparámetros
- Monte Carlo es claramente el mejor algoritmo para este entorno con esta configuración
