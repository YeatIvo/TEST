# Paper vs. Backtest (Alpaca Paper)

- Tage: 20 · Paper -0.85% · Backtest +1.03% · grösste Tageslücke 4.26%
- Gruppen: {'rules': 8, 'rounding': 6, 'fills': 5, 'limits': 1}
- Fazit: ⚠️ Unerklärte Lücken (rules) – Bot tut etwas, das die Regeln nicht sagen. Prüfen!

| Datum | Gruppe | Ticker | % | $ | Erklärung |
|---|---|---|---|---|---|
| 2026-11-16 | fills | GLD | -0.03% | 31 | GLD buy gefüllt zu 354.02 statt Open 354.13 |
| 2026-11-25 | fills | GLD | +4.19% | 2,076 | GLD sell gefüllt zu 331.32 statt Open 318.01 |
| 2026-12-07 | fills | GLD | -0.91% | 22 | GLD buy gefüllt zu 341.56 statt Open 344.70 |
| 2026-12-09 | fills | XLY | -0.67% | 64 | XLY buy gefüllt zu 116.44 statt Open 117.23 |
| 2026-12-14 | fills | GLD | +0.85% | 23 | GLD sell gefüllt zu 341.42 statt Open 338.54 |
| 2026-11-13 | rounding | GLD | +0.14% | 139 | GLD: $139 bleiben wegen ganzer Aktien in Cash |
| 2026-11-17 | rounding | SPY | +0.30% | 298 | SPY: $298 bleiben wegen ganzer Aktien in Cash |
| 2026-11-17 | rounding | XLY | +0.10% | 101 | XLY: $101 bleiben wegen ganzer Aktien in Cash |
| 2026-11-18 | limits | SPY | +0.00% | 0 | SPY-Einstieg blockiert |
| 2026-12-03 | rounding | GLD | +45.64% | 42,908 | GLD: $42,908 bleiben wegen ganzer Aktien in Cash |
| 2026-12-07 | rounding | XLY | +0.04% | 38 | XLY: $38 bleiben wegen ganzer Aktien in Cash |
| 2026-12-17 | rounding | GLD | +44.78% | 42,092 | GLD: $42,092 bleiben wegen ganzer Aktien in Cash |
| 2026-11-24 | rules |  | +4.26% | 0 | 2026-11-24: Paper +3.13% vs. Backtest -1.14% – unerklärt |
| 2026-12-02 | rules |  | -0.86% | 0 | 2026-12-02: Paper -0.20% vs. Backtest +0.66% – unerklärt |
| 2026-12-10 | rules |  | +3.33% | 0 | 2026-12-10: Paper +1.08% vs. Backtest -2.25% – unerklärt |
| 2026-12-11 | rules |  | -2.66% | 0 | 2026-12-11: Paper -2.19% vs. Backtest +0.47% – unerklärt |
| 2026-12-15 | rules |  | -1.06% | 0 | 2026-12-15: Paper -0.70% vs. Backtest +0.36% – unerklärt |
| 2026-12-16 | rules |  | +0.92% | 0 | 2026-12-16: Paper +0.34% vs. Backtest -0.58% – unerklärt |
| 2026-12-17 | rules |  | -1.29% | 0 | 2026-12-17: Paper -0.56% vs. Backtest +0.73% – unerklärt |
| 2026-12-18 | rules |  | +1.39% | 0 | 2026-12-18: Paper +0.72% vs. Backtest -0.67% – unerklärt |
