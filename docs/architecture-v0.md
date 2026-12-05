# Architecture v0 (Dec 5)

Question: how does weather affect NYC taxi trips, fares and tips by hour and zone?

## Sources
- NYC TLC taxi trip files (Parquet, monthly)
- Open-Meteo weather API (JSON)

## Flow (first guess)
Sources -> Ingestion (Python) -> Raw storage -> Cleaning -> Star schema -> Marts -> Answer

## Layers
1. Raw: data exactly as received
2. Staged: cleaned and typed
3. Curated: facts and dimensions
4. Marts: tables that answer the question

## Open questions
- Where should the raw data live?
- What runs this every day?
- How do I know when it breaks?
