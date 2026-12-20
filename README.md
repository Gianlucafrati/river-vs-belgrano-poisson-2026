# River vs. Belgrano · Trofeo de Campeones 2026 (Poisson + Shotmap)

Análisis estadístico de punta a punta de la final del **Trofeo de Campeones 2026** (19/12/2026, Estadio Mario Alberto Kempes, Córdoba):

1. **Previa:** modelo bivariado de Poisson en cancha neutral usando la Tabla Anual LPF 2026.
2. **Validación post-partido:** contraste de la proyección frente al **4-0** real.
3. **Análisis espacial:** mapa de tiros y heatmap de densidad (KDE) con las coordenadas reales de los **34 remates** del partido.

## 1. Modelo previo (Poisson bivariado)

A partir de los **32 partidos regulares por equipo** de la Tabla Anual 2026 (30 equipos, promedio $\mu_{\text{liga}} = 1{,}09$ goles/equipo por partido):

$$\text{Ataque}_i = \frac{\text{GF}_i / 32}{\mu_{\text{liga}}}, \qquad \text{Defensa}_i = \frac{\text{GC}_i / 32}{\mu_{\text{liga}}}$$

$$\lambda_{\text{River}} = \text{Ataque}_{\text{River}} \times \text{Defensa}_{\text{Belgrano}} \times \mu_{\text{liga}} = 1{,}08$$

$$\lambda_{\text{Belgrano}} = \text{Ataque}_{\text{Belgrano}} \times \text{Defensa}_{\text{River}} \times \mu_{\text{liga}} = 0{,}79$$

- **Probabilidades en 90 min:** River **41,9%** · Empate (alargue/penales) **31,6%** · Belgrano **26,5%**
- **Marcadores más probables:** `1-0` (16,6%), `0-0` (15,4%), `1-1` (13,2%), `0-1` (12,2%) y `2-0` (9,0%).

[river_vs_belgrano_poisson_2026.png]

## 2. Validación post-partido (River 4 - 0 Belgrano)

**Goles:** Sebastián Driussi (32' PT), Thiago Almada (53'), Gonzalo Montiel (61') y Ángel Correa (77').

- El modelo acertó al ganador en los 90 minutos (**River, 41,9%**).
- El marcador exacto (`4-0`) tenía apenas **0,9%** de probabilidad en la matriz previa.
- **Por qué se abrió tanto:** tras el 1-0 se rompió el supuesto de independencia entre goles que asume Poisson (3 goles en el segundo tiempo) y pesó la diferencia de ritmo (Belgrano llegó con **29 días** sin competencia oficial vs. **7 días** de River).

[river_vs_belgrano_validacion_2026.png]

## 3. Mapa de tiros y heatmap de remates (34 tiros)

| Métrica | River Plate | Belgrano |
| :--- | :---: | :---: |
| Remates totales | **21** | **13** |
| Remates dentro del área | 13 | 9 |
| Remates al arco (goles / atajados) | 9 (4 / 5) | 4 (0 / 4) |
| Bloqueados / desviados | 7 / 5 | 4 / 5 |
| Distancia promedio al arco | **17,7 m** | **18,3 m** |

- River convirtió **2 de sus 4 goles desde adentro del área chica** (Driussi 32' y Montiel 61').
- Belgrano concentró la mayoría de sus disparos cerca del punto penal, sin lograr ingresar al área chica.

[shotmap_heatmap_river_belgrano_2026.png]

## Estructura del repositorio

- `analisis_poisson.py` — Modelo de Poisson previo y gráfico de probabilidades.
- `validacion_post_partido.py` — Comparación del modelo contra el `4-0` real.
- `mapa_tiros_kde.py` — Mapa de tiros y heatmap KDE leyendo el CSV limpio.
- `tiros_river_belgrano_2026.csv` — Dataset de los 34 remates (coordenadas y distancia al arco en metros).

## Cómo ejecutarlo

```bash
pip install numpy pandas matplotlib scipy
python analisis_poisson.py
python validacion_post_partido.py
python mapa_tiros_kde.py
