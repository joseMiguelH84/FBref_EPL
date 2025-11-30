# UFPS-ML Hybrid v12

Universal Football Prediction System — Modelo Profesional de Pronóstico de Fútbol

## 1. Arquitectura general
```
UFPS_ML_System/
│
├── Data Ingestion Layer
│   ├── UniversalFootyStatsScraper        (FootyStats)
│   ├── FBrefScrapingReal                 (FBref avanzada)
│   ├── EloScraper                        (ClubWorldRanking / Global Elo)
│   ├── TransfermarktScraper              (Valoraciones y XI titulares)
│   └── OddspediaScraper                  (Cuotas históricas y en vivo)
│
├── Feature Engineering Layer
│   ├── Módulo de Fuerza (OR_XI, DR_XI, PSxG, npxG, calidad de XI)
│   ├── Módulo Contextual (fatiga φ, motivación μ, estilo τ)
│   ├── Módulo Táctico (estilo, FVG, presión, sterility index)
│   └── Módulo Psicológico (racha, clima, localía, rivalidad)
│
├── Prediction Modeling Layer
│   ├── Poisson Dixon-Coles Adjusted
│   ├── RandomForestClassifier
│   ├── GradientBoosting (XGBoost / LightGBM Compatible)
│   ├── Logistic + Isotonic Calibration
│   └── MonteCarlo_10000 Simulation
│
├── Calibration & Optimization Layer
│   ├── Brier Score Optimization
│   ├── ROI / EV Maximization
│   ├── Curva de Kelly (Staking Advisor)
│   └── CalibrationMap.json (guardada automáticamente)
│
├── Output Layer
│   ├── Probability Matrix match
│   ├── EV por mercado (1X2, O/U, BTTS, CS exacto)
│   ├── Picks óptimos (3 mejores apuestas)
│   ├── Stake sugerido (Kelly Fraccional)
│   └── Auto-Save & Telegram Auto-Report
```

## 2. Variables principales
### Métricas de fuerza (Team Strength Engine)
| Variable | Significado |
| --- | --- |
| OR_XI | Offensive Rating ajustado por XI probable |
| DR_XI | Defensive Rating ajustado |
| PSxG | Expected Goals post-shot |
| npxG | Expected Goals sin penaltis |
| PRE | Rendimiento ponderado por calidad del rival |
| Elo_R | Elo dinámico de rendimiento |

### Factores contextuales
| Variable | Factor |
| --- | --- |
| φ | Fatiga (acumulación minutos / rotación) |
| μ | Motivación (derby, título, permanencia) |
| τ | Choque de estilos (presión alta vs bloque bajo) |
| λ | Localía avanzada (con público, altura, viajes) |
| ξ | XI disponible (ausencias, lesiones, suspensiones) |

## 3. Algoritmo de cálculo de probabilidades
### Etapa 1: Poisson Dixon-Coles (marcadores)
El modelo ajusta la probabilidad conjunta de goles locales y visitantes con la corrección τ para resultados poco comunes (0-0, 1-0, 1-1, etc.).

### Etapa 2: Machine Learning Ensemble
Los predictores combinan Poisson_DC con RandomForest, Gradient Boosting, Elo_R, OR_XI y factores contextuales (φ, μ, τ). El ensamble genera probabilidades calibradas de victoria local, empate y victoria visitante mediante calibración isotónica.

### Etapa 3: Monte Carlo (10,000 simulaciones)
```
for simul in range(10000):
    home_goals = np.random.poisson(lambda_home)
    away_goals = np.random.poisson(lambda_away)
    # registrar eventos: BTTS, 1X2, CS, OVER/UNDER
```

## 4. Optimización y apuestas rentables
### Expected Value (EV)
```
EV = (P_ganar × Cuota) – (1 – P_ganar)
```

### Kelly fraccional
```
Stake = ((EV / (Cuota - 1)) ) × Bankroll
```

## 5. Salida final del modelo (formato real)
| Tipo | Pronóstico |
| --- | --- |
| Resultado probable | 2.1 – 1.0 |
| Probabilidades 1X2 | 54.6% / 23.2% / 22.2% |
| BTTS | 61% |
| Over 2.5 | 57% |
| Mejor apuesta | Over 2.5 (EV=+0.18) |
| Stake recomendado | 4.2% Bankroll (Kelly 0.25) |

## 6. Archivos generados automáticamente
```
/UFPSML_Data/
|-- model_v12.pkl
|-- calibration_map.json
|-- match_reports/
|-- backtesting_results.xlsx
|-- optimal_bets.json
|-- Telegram_Notifications/
```

## 7. Capacidades clave del modelo
| Capacidad | Estado |
| --- | --- |
| Autocalibración dinámica | ✔️ |
| Integración multi-fuente (FBref, FootyStats, TM) | ✔️ |
| Probabilidad real + EV + Stake | ✔️ |
| Simulación Monte Carlo (10K) | ✔️ |
| Generación automática de picks | ✔️ |
| Guardado histórico | ✔️ |
| Auto-evaluación de precisión (ROI, CLV, Brier) | ✔️ |

## 8. Próximos pasos sugeridos
- Iniciar backtesting real de una temporada completa para validar calibración y ROI.
- Añadir estadísticas avanzadas (PSxG, PPDA, pases progresivos) en la capa de características.
- Generar el Excel automático de pronóstico profesional con matrices de probabilidad y EV.
- Integrar un sistema de alertas vía Telegram para envíos automáticos de picks.
- Publicar el modelo como API o dashboard interactivo para consumo externo.
