# IPO américaines et régimes de taux (2019-2024)

Projet SAE de première année du cycle ingénieur (CY Tech, ING1 FISA Mathématiques appliquées, parcours Ingénierie financière, 2025-2026), réalisé en équipe de quatre.
La question : l'environnement de taux élevés de 2022-2024 a-t-il modifié les caractéristiques et la performance des entreprises introduites en bourse aux États-Unis, par rapport à la période de taux bas 2019-2021 ? L'échantillon principal compte 407 IPO du NYSE et du Nasdaq dont le prix d'offre est connu.

## Contenu de l'analyse

- **H1, sélection des entreprises** : chiffre d'affaires LTM et part d'entreprises rentables, par cohorte.
- **H2, underpricing du premier jour** : comparaison des deux cohortes et régression sur le taux Fed.
- **H3, performance à 30 jours** depuis le prix d'offre : trajectoires en base 100 et ventilation par secteur.
- **H4, performance à 12 mois** depuis le prix d'offre, par secteur, et comparaison selon le niveau du taux Fed (`performance_12m_h4.ipynb`).
- **Rendements journaliers sur 12 mois** (`final/daily_returns_12m_graphiques.ipynb`) : trajectoire agrégée, distributions par trimestre, top et flop 15, volatilité réalisée annualisée.

## Points techniques

- Audit des clés de jointure entre sources avant fusion (CUSIP, ticker + date d'IPO, ticker + nom, ticker seul) et repérage des tickers `split_suspect`, dont la clôture du premier jour vaut plus de 5 fois ou moins de 0,2 fois le prix d'offre (cours ajustés après un reverse split).
- Rendements à 30 jours et 12 mois recalculés depuis le prix d'offre (`return_30d_offer`, `return_12m_offer`), à côté des rendements depuis la clôture du premier jour.
- Tests entre cohortes : Mann-Whitney U, test z de proportions, t de Welch ; intervalles de confiance par bootstrap (5 000 tirages).
- Régression OLS (statsmodels) de l'underpricing sur le taux Fed, le log de la taille de l'offre et le soutien par un fonds de private equity.
- Sources croisées : bases de Jay Ritter, prix d'offre tirés des dépôts SEC, taux FRED, cours yfinance mis en cache dans `data/raw/daily_returns_cache.csv`.

## Stack

Python 3, pandas, NumPy, SciPy, statsmodels, Matplotlib, seaborn, yfinance, openpyxl, Jupyter.

## Arborescence

```text
.
├── results/MAIN_ANALYSIS.ipynb   # notebook de référence (H1 à H4)
├── performance_12m_h4.ipynb      # performance à 12 mois par cohorte et selon le taux Fed
├── final/                        # variante du notebook principal, rendements journaliers, figures
├── data/raw/                     # données sources (Excel, CSV)
├── src/analysis.py               # fonctions utilitaires (non importées par les notebooks)
├── docs/Livrable2.pdf            # rapport du livrable 2
├── slides/rendu.html             # diapositives de la soutenance
├── nb_jup/archive/, _archive_old/  # anciennes versions
└── requirements.txt
```

## Installation et lancement

```bash
pip install -r requirements.txt
jupyter notebook results/MAIN_ANALYSIS.ipynb
```

Exécuter toutes les cellules : le notebook lit `../data/raw/` et enregistre ses figures dans `results/figures/` (non versionné).
`performance_12m_h4.ipynb` s'ouvre depuis la racine du dépôt ; il lit le cache de cours et ne télécharge avec yfinance que s'il est absent.

## Auteurs

Simon Hamelin ([@Simonhamel1](https://github.com/Simonhamel1), [@simonhamelin](https://github.com/simonhamelin)), Damien Kae-Nune ([@Dmkn78](https://github.com/Dmkn78)), Francisco Tornos, Yanis Amaouche.
