# ☀️ Liga de Pronóstico Solar Colombia — Leaderboard

_Actualizado: 2027-01-02 13:01 (hora Colombia) · Métrica: MAE en horas de sol (06–18 h) · Skill = 1 − MAE/MAE_persistencia (positivo = le ganas a la persistencia)_

## 🏆 Liga oficial (predicciones hechas ANTES de conocer el dato real)

| # | Modelo | Autor | Días | MAE (MWh) | nMAE | Skill vs persistencia |
|---|---|---|---|---|---|---|
| 🥇 | SolarNet-GRU | profe | 53 | 183.0 | 11.8% | +11.3% |
| 🥈 | Persistencia × radiación | profe | 53 | 187.9 | 12.2% | +20.9% |
| 🥉 | Persistencia | profe | 53 | 277.5 | 18.0% | — |

![último día](resultados/ultimo_dia.png)

## 🧪 Backtest (días pasados, para arrancar en frío)

_Ojo: en el backtest el 'pronóstico' de clima es casi el clima observado → resultados optimistas._

_Aún no hay días calificados: XM publica con 1-2 días de rezago._
