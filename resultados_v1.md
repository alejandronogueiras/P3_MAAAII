# Resultados v1

## Configuración
- N_BINS = 10
- N_ACCIONES = 5 → [-2, -1, 0, 1, 2]
- num_episodios = 500
- ALPHA = 0.1
- EPSILON = 0.25
- GAMMA = 0.9

## Retorno medio últimos 100 episodios (episodio 499)

| Algoritmo | Retorno medio |
|---|---|
| Q-Learning | -997.86 |
| SARSA | -999.45 |
| Monte Carlo | -596.06 |

## Experimento de ruido (p=0.05, política greedy, 100 episodios)

| Algoritmo | Retorno medio | Desviación |
|---|---|---|
| Q-Learning | -1011.26 | ± 239.09 |
| SARSA | -937.68 | ± 467.14 |
| Monte Carlo | -382.36 | ± 362.60 |

## Observaciones
- Monte Carlo obtiene mejor retorno medio y es más robusto al ruido
- Q-Learning y SARSA convergen de forma similar entre sí
- Con 10 bins y 500 episodios ningún algoritmo consigue mantener el péndulo arriba de forma consistente
