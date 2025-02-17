# AI-READI EHR OMOP CDM Data Ingestion and Harmonization

When site data is submitted in the OMOP CDM format, the terminology translation step in the ingestion pipeline is skipped. This is because the data has already undergone translation at the data partner site, where concepts are coded using _concept_id.

However, semantic drift occurs when different versions of the OMOP vocabulary tables are used prior to data submission. Below is a list of the OMOP vocabulary versions used by the site:

[Insert Image: Figure 2]

This discrepancy leads to data quality issues in the N3C Enclave, where the latest unified version of the OMOP vocabulary tables is used. Older vocabulary versions may contain deprecated, deleted, updated, or newly added concepts compared to the latest release. As a result, OMOP CDM data processed with outdated vocabulary versions may exhibit terminology drift, affecting concept sets used in phenotype definitions.

The impact of this terminology drift increases as the version gap widens, as more concepts may become non-standard with each vocabulary update. This misalignment poses challenges for downstream analyses that rely on consistent, standardized terminologies.