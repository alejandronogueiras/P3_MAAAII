# Resultados v4

## Configuración
- N_BINS = 20
- N_ACCIONES = 5 → [-2, -1, 0, 1, 2]
- num_episodios = 10000
- ALPHA = 0.1
- EPSILON = 0.25
- GAMMA = 0.9

## Retorno medio últimos 100 episodios (episodio 9999)

| Algoritmo | Retorno medio |
|---|---|
| Q-Learning | -401.11 |
| SARSA | -367.44 |
| Monte Carlo | -299.14 |

## Experimento de ruido (p=0.05, política greedy, 100 episodios)

| Algoritmo | Retorno medio | Desviación |
|---|---|---|
| Q-Learning | -209.01 | ± 133.05 |
| SARSA | -257.16 | ± 245.68 |
| Monte Carlo | -218.03 | ± 152.34 |

## Evolución completa

| Algoritmo | v1 (10b,500ep) | v2 (20b,2000ep) | v3 (20b,5000ep) | v4 (20b,10000ep) |
|---|---|---|---|---|
| Q-Learning | -997.86 | -938.92 | -570.93 | -401.11 |
| SARSA | -999.45 | -916.11 | -537.74 | -367.44 |
| Monte Carlo | -596.06 | -303.59 | -298.90 | -299.14 |

## Observaciones
- Monte Carlo convergió rápido (~2000 ep) y se estabilizó en torno a -299
- Q-Learning y SARSA siguen mejorando con más episodios — convergen más lento pero alcanzan niveles similares
- Con 10000 episodios los tres son casi iguales en robustez al ruido
- SARSA alcanzó -2.2 en el último episodio — péndulo casi perfecto
