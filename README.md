# River vs. Belgrano · Trofeo de Campeones 2026 (Modelo de Poisson)

Análisis estadístico previo a la final del **Trofeo de Campeones 2026** (sábado 19 de diciembre de 2026, 19:30 hs, Estadio Mario Alberto Kempes, Córdoba) utilizando una distribución bivariada de Poisson ajustada por fuerza ofensiva y defensiva relativa a la liga.

[river_vs_belgrano_poisson_2026.png]

## Pregunta

¿Qué probabilidades estiman los datos históricos de la temporada 2026 para los 90 minutos reglamentarios en cancha neutral, y qué factores de contexto quedan fuera del modelo?

## Metodología

A partir de los **32 partidos regulares por equipo** de la Tabla Anual de la Liga Profesional 2026 (30 equipos, promedio global $\mu_{\text{liga}} = 1{,}09$ goles por equipo por partido):

1. Se calculan la fuerza ofensiva y defensiva relativa de cada equipo:
   $$\text{Ataque}_i = \frac{\text{GF}_i / 32}{\mu_{\text{liga}}}, \qquad \text{Defensa}_i = \frac{\text{GC}_i / 32}{\mu_{\text{liga}}}$$
2. En cancha neutral, los goles esperados ($\lambda$) se obtienen como:
   $$\lambda_{\text{River}} = \text{Ataque}_{\text{River}} \times \text{Defensa}_{\text{Belgrano}} \times \mu_{\text{liga}} = 1{,}08$$
   $$\lambda_{\text{Belgrano}} = \text{Ataque}_{\text{Belgrano}} \times \text{Defensa}_{\text{River}} \times \mu_{\text{liga}} = 0{,}79$$
3. Se construye la matriz de probabilidad conjunta para marcadores $0\text{–}10 \times 0\text{–}10$ asumiendo independencia entre los goles de ambos equipos.

## Resumen de resultados (90 minutos)

| Métrica | River Plate | Belgrano |
| :--- | :---: | :---: |
| PJ regulares (2026) | 32 | 32 |
| Goles a favor / en contra | 43 / 26 | 34 / 28 |
| Goles esperados ($\lambda$) | **1,08** | **0,79** |
| Probabilidad de victoria (90') | **41,9%** | **26,5%** |

- **Probabilidad de empate (alargue / penales):** **31,6%**
- **Marcadores más probables:** `1-0` (16,6%), `0-0` (15,4%), `1-1` (13,2%), `0-1` (12,2%) y `2-0` (9,0%).

## Limitaciones y contexto fuera del modelo

- **Independencia y empates bajos:** El modelo de Poisson bivariado independiente suele subestimar ligeramente empates cerrados (`0-0`, `1-1`). Una mejora natural es aplicar la corrección de **Dixon-Coles**.
- **Ritmo de competencia:** River llega con **7 días** desde la final del Clausura (12/12, 120 minutos y penales vs. Rosario Central), mientras que Belgrano no disputa un partido oficial desde el 20/11 (**29 días**).
- **Antecedentes 2026:** Se enfrentaron tres veces en el año (`3-0` River en el Apertura, `3-2` Belgrano en la final del Apertura en el Kempes con goles a los 85' y 88', y `3-0` River en el Clausura).

## Cómo ejecutarlo

```bash
pip install numpy matplotlib
python analisis_poisson.py


## Fuentes

- **Tabla Anual Liga Profesional 2026 (32 PJ, GF y GC):** [Canchallena (La Nación)](https://canchallena.lanacion.com.ar/futbol/tabla-anual/) · [Clarín Deportes](https://www.clarin.com/deportes/tablas-torneo-clausura-2026-lucha-anual-rojo-vivo-river-cayo-barracas-dio-paso_0_QyI0P7L7nD.html)
- **Comparativa estadística de campeones (20 PJ incl. playoffs):** [365Scores](https://www.365scores.com/es/news/river-belgrano-comparacion-campeones/)
- **Contexto del partido (descanso 7 vs. 29 días, sede y cruces 2026):** [La Nación](https://www.lanacion.com.ar/deportes/futbol/river-vs-belgrano-cuando-es-el-partido-del-trofeo-de-campeones-2026-nid18122026/) · [TyC Sports](https://www.tycsports.com/liga-profesional-de-futbol/trofeo-de-campeones-2026-cuando-se-juega-fecha-y-sede-id774653.html)
- **Resumen general del torneo:** [El Gráfico — Los 50 datos del Clausura 2026](https://www.elgrafico.com.ar/articulo/primera-division/104501/los-50-datos-que-dejo-el-clausura-2026-de-la-estrella-38-de-river-a-los-numeros-definitivos-del-anio)
