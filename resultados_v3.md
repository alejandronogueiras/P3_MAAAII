# Resultados v3

## Configuración
- N_BINS = 20
- N_ACCIONES = 5 → [-2, -1, 0, 1, 2]
- num_episodios = 5000
- ALPHA = 0.1
- EPSILON = 0.25
- GAMMA = 0.9

## Retorno medio últimos 100 episodios (episodio 4999)

| Algoritmo | Retorno medio |
|---|---|
| Q-Learning | -570.93 |
| SARSA | -537.74 |
| Monte Carlo | -298.90 |

## Experimento de ruido (p=0.05, política greedy, 100 episodios)

| Algoritmo | Retorno medio | Desviación |
|---|---|---|
| Q-Learning | -386.61 | ± 313.81 |
| SARSA | -338.82 | ± 277.63 |
| Monte Carlo | -192.26 | ± 148.73 |

## Comparativa v1 → v2 → v3

| Algoritmo | v1 (10b, 500ep) | v2 (20b, 2000ep) | v3 (20b, 5000ep) |
|---|---|---|---|
| Q-Learning | -997.86 | -938.92 | -570.93 |
| SARSA | -999.45 | -916.11 | -537.74 |
| Monte Carlo | -596.06 | -303.59 | -298.90 |

## Observaciones
- Q-Learning y SARSA mejoran mucho con 5000 episodios
- Monte Carlo ya casi había convergido en v2 — poca mejora adicional
- Monte Carlo sigue siendo el más robusto al ruido con menor desviación
- Episodio final de Monte Carlo alcanzó -3.25 — péndulo casi en posición vertical
