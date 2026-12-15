# France Real Estate Transactions — English Sample

Free sample of the **France Real Estate Transactions — English Dataset**: 281 rows (Gironde department, 2025 transactions, every 280th disposition group) with the full 50-column schema. The sample is 0.003% of the product and contains no 2026 data.

## What the full dataset adds

- **3,235,428 transactions (8,996,395 lot/parcel rows)** (this sample: 281 rows, Gironde 2025 only) — **2024-01-01 to 2026-06-30**, 97 departments, in the same 50-column English schema as this sample.
- Transactions restructured from lots/parcels (`mutation_id`); prices in EUR and USD (ECB annual-average rates); price/m² on a whole-disposition basis; INSEE commune codes and cadastral references. Measured median price €143,000.
- A data dictionary with measured fill rates and a validation report; honest limits (Alsace, Moselle and Mayotte absent from DVF; declared deed prices) are stated on the product page.

- **Full dataset ($59, one-time):** https://temanashi.gumroad.com/l/ylqhah?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate
- **Twice-yearly updates ($9/month):** https://temanashi.gumroad.com/l/lbwwto?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate
- **Free sample on Gumroad ($0, same records as here):** https://temanashi.gumroad.com/l/psohm?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate
- Paris only? The Paris Property Transactions cut (98,448 transactions, median €335,000, median €9,494/m²) is $29: https://temanashi.gumroad.com/l/yrrlh?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate
- **Buying more than one country?** The 6-country bundle (Japan · Chile · Brazil · Ukraine · France · Thailand; $354 separately) is $199: https://temanashi.gumroad.com/l/myfyi?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate

The full dataset holds 3,235,428 transactions (8,996,395 lot/parcel rows), 2024-01-01 to 2026-06-30, across 97 departments, from DGFiP's DVF (Demandes de valeurs foncières) official transaction records, restructured into transactions (`mutation_id` groups lots/parcels) and translated into English. Prices in EUR and USD (ECB annual-average rates); price/m² on a whole-disposition basis; INSEE commune codes and cadastral references.

Measured on the full build: median transaction price €143,000; median built price/m² €2,740 (apartments) / €1,600 (houses), whole-disposition basis.

- Full dataset ($59): https://temanashi.gumroad.com/l/ylqhah?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate
- Twice-yearly updates ($9/month): https://temanashi.gumroad.com/l/lbwwto?utm_source=github&utm_medium=readme&utm_campaign=france-real-estate
- Product page, dictionary and validation: https://temanashi.pages.dev/en/data/france-real-estate-transactions/

Files: `sample_rows.csv` (281 rows), `data_dictionary.csv` (all 50 columns with measured fill rates).

Honest limits: Alsace (Bas-Rhin, Haut-Rhin), Moselle and Mayotte are not in DVF and are absent; prices are declared deed prices, not valuations; 2026 is first-half only; commune and street names stay in French; no geographic coordinates in this edition.

Source: Direction Générale des Finances Publiques (DGFiP), "Demandes de valeurs foncières", via data.gouv.fr (source files last updated 2026-10-12), Licence Ouverte / Open Licence 2.0. Independent derivative work by TEMANASHI; not endorsed by DGFiP or data.gouv.fr.
