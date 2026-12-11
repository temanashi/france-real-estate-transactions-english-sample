# France Real Estate Transactions — English Sample

Free sample of the **France Real Estate Transactions — English Dataset**: 281 rows (Gironde department, 2025 transactions, every 280th disposition group) with the full 50-column schema. The sample is 0.003% of the product and contains no 2026 data.

The full dataset holds 3,235,428 transactions (8,996,395 lot/parcel rows), 2024-01-01 to 2026-06-30, across 97 departments, from DGFiP's DVF (Demandes de valeurs foncières) official transaction records, restructured into transactions (`mutation_id` groups lots/parcels) and translated into English. Prices in EUR and USD (ECB annual-average rates); price/m² on a whole-disposition basis; INSEE commune codes and cadastral references.

Measured on the full build: median transaction price €143,000; median built price/m² €2,740 (apartments) / €1,600 (houses), whole-disposition basis.

- Full dataset ($59): https://temanashi.gumroad.com/l/ylqhah
- Twice-yearly updates ($9/month): https://temanashi.gumroad.com/l/lbwwto
- Product page, dictionary and validation: https://temanashi.pages.dev/en/data/france-real-estate-transactions/

Files: `sample_rows.csv` (281 rows), `sample_rows.parquet` (same rows), `data_dictionary.csv` (all 50 columns with measured fill rates).

Honest limits: Alsace (Bas-Rhin, Haut-Rhin), Moselle and Mayotte are not in DVF and are absent; prices are declared deed prices, not valuations; 2026 is first-half only; commune and street names stay in French; no geographic coordinates in this edition.

Source: Direction Générale des Finances Publiques (DGFiP), "Demandes de valeurs foncières", via data.gouv.fr (source files last updated 2026-10-12), Licence Ouverte / Open Licence 2.0. Independent derivative work by TEMANASHI; not endorsed by DGFiP or data.gouv.fr.
