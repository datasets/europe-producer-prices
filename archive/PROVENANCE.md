# Provenance

`sts_inppd_m-industry.tsv.gz` (sha256 c6cffd187f844a5c9a725a1615d78ef0cac8ee7823e5d0f2336243919499220e): first of three extracts from Eurostat's table "Producer prices in industry, domestic market - monthly data" (sts_inppd_m, https://doi.org/10.2908/STS_INPPD_M), taken from its API on 27 December 2026 with User-Agent `DataHub (+https://datahub.io)`: domestic producer prices (PRC_PRR_DOM), not adjusted for season, 2021 = 100, from January 2000.

- `sts_inppd_m-industry.tsv.gz`: mining, manufacturing, electricity and gas, and water supply (B-E36).
- `sts_inppd_m-manufacturing.tsv.gz`: manufacturing (C).
- `sts_inppd_m-energy.tsv.gz`: energy (MIG_NRG).

They are snapshots; the scheduled job updates `data/` only.

Licence: Eurostat allows reuse, commercial or not, with credit (https://ec.europa.eu/eurostat/help/copyright-notice). This dataset is CC BY 4.0. Eurostat is not responsible for the result.

Changes made: the three joined into one row per country and month; changes on a year worked out; older make-ups of the euro area left out; Greece coded GR. No figure altered.
