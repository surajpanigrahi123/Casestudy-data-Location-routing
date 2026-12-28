# Evidence for the evacuation fraction chi

chi is the share of the affected population that needs transport to a shelter. It has two tiers.

## Tier 1: road-accessible villages (emergency-care transfers)

Injured persons plus pre-emptive medical and obstetric transfers, divided by the affected population. Figures are from the Special Relief Commissioner (SRC), Odisha: annual reports and event memoranda.

| Event | Injured | Medical/obstetric transfers | Affected population | Share |
|---|---|---|---|---|
| Bulbul 2019 | 8 | not reported | 3,808,581 | 0.0002% |
| Phailin and floods 2013 | 81 | not reported | 13,235,981 | 0.0006% |
| Titli 2018 | not reported | 123 | 6,011,000 | 0.0020% |
| Yaas 2021 | 0 | 365 | 8,691,000 | 0.0042% |
| Fani 2019 | 12 | 1,945 | 15,994,000 | 0.0122% |
| Amphan 2020 | 2 | 1,885 | 4,526,000 | 0.0417% |
| Dana 2024 | 0 | 4,431 | 4,104,000 | 0.108% |

The nominal value is the median over the five events with medical/obstetric transfer figures (Titli, Yaas, Fani, Amphan, Dana): 0.012%. Bulbul and Phailin have injury counts only and are listed for completeness.

Values used in the model: nominal chi0 = 0.00012 (0.012%), intensity-5 target 0.00108 (0.108%, Dana 2024).

## Tier 2: villages cut off by road (assisted evacuation)

The SRC "persons rescued" figures correspond to roughly 1-5% of the affected population. The 2019 flood figure (59,173 persons) is an upper bound, because the report notes that some districts counted evacuated persons as rescued.

Values used in the model: nominal chi0 = 0.014, intensity-5 target 0.05.

Documents and page references are listed in `1_Raw_data/E_Disaster_records_2010-2025/SOURCES.md`.
