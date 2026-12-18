# Health data warehouse: the 5 Vs of Big Data

**[▶ Try the tool online](https://valentin-auger-laboratoire.github.io/portfolio/outils/entrepot-sante/)** · [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/)

![Preview of the tool](images/apercu.jpg)

Personal project (November 2026), built after my course on Data Mining, data warehouses, visualisation, Big Data and NoSQL for healthcare systems (EPISEN).

A group of three fictitious hospitals wants to analyse its hospital stays. Each site sends its data in its own format, with its own errors, while the bedside monitors produce a continuous stream. The tool follows the whole path, from raw messages to indicators and data mining, illustrating the **5 Vs**:

| V | Tab | What it shows |
|---|---|---|
| **Velocity** | 1 | Monitor stream (heart rate, SpO₂): queue, incoming / processed rate, lag, 10 s sliding window per bed, desaturation alerts. If capacity is lower than the incoming rate, the queue grows without end. Volume produced per day and per year. |
| **Variety** | 2 | The same stay in **HL7 v2.5** (site A), **FHIR R4** as JSON (site B) and **CSV** with dd/mm/yyyy dates, decimal commas and units in **mg/dL** (site C), then the common model after parsing. |
| **Veracity** | 3 | Errors injected at sending time (duplicates, misspelt labels, mmol/L in the mg/dL column, impossible values, inverted dates, missing sex), quality rules, detection rate, score per site and effect on the indicators before and after cleaning. |
| **Value** | 4 | Star-schema warehouse (fait_sejour fact table + time, ward, diagnosis and patient dimensions + bridge table), pseudonymisation of the identifier, OLAP cube with roll-up / drill-down and slice / dice, and the equivalent SQL `GROUP BY ROLLUP` query. |
| **Volume** | 5 | A patient seen as a **NoSQL document** or as rows in 5 SQL tables; **MapReduce** distributed over 1 to 12 nodes (map, combiner, hash shuffle, reduce), with the number of pairs exchanged. |
| Course | 6 | **Data lake, Parquet, Spark**: structured / semi-structured / unstructured, metadata, lake zones (raw, computed, business), ETL or ELT, batch or real-time processing, **CSV versus Parquet-like columnar storage** (dictionary, row groups with min/max, partitions), **scale up / scale out** (partitions, Amdahl's law, skew, node failure), Spark-like **lazy evaluation** (naive / optimised plan) and **ACID transactions** with time travel. |
| Mining | 7 | **k-means++** on patient profiles (inertia elbow, silhouette, projection on the **PCA**) and **association rules** (Apriori: support, confidence, lift). |

### Example results (default data)

- **Veracity**: without cleaning, the mean blood glucose of diabetic patients comes out at **33.9 mmol/L**, because of unconverted mg/dL and mmol/L values slipped into the mg/dL column. After cleaning, it comes out at **9.06 mmol/L**, like the true value. Duplicates, inverted dates, labels and missing sex: 100 % found, with no false alert.
- **Volume**: with a local combiner, MapReduce exchanges **204 pairs** instead of **4,476**, for exactly the same result as direct counting.
- **Mining**: Apriori finds the links built into the generator (apixaban → atrial fibrillation, confidence 100 %; salbutamol → COPD, confidence 100 %; type 2 diabetes → metformin, confidence ≈ 75 %).

## Files

| File | Purpose |
|---|---|
| `entrepot.js` | Dependency-free engine: fictitious data generator, writing and parsing of the three formats, quality rules, warehouse, OLAP cube, NoSQL, MapReduce, k-means, silhouette, PCA, Apriori, real-time stream |
| `app.js`, `index.html` | Interface (7 tabs, French and English) |
| `commun.js`, `commun.css` | Charts and theme shared with the other portfolio tools |
| `stockage.js` | Tab 6: columnar formats, partitions, task scheduling, mini lazy DataFrame, transactional table |
| `tests/test.js` | 117 checks: `node tests/test.js` |

## What is checked (`tests/test.js`)

- The three formats are read back **without any loss** on the 2,470 stays.
- No false alert on clean data.
- Each type of injected error is found (100 % for duplicates, labels, dates and missing sex; > 97 % for units; > 90 % for impossible values).
- After cleaning, lengths of stay and wards are identical to the truth.
- Cube: sum of the cells = total, aggregated months = year, exact slice and dice.
- No identifier in clear text in the warehouse, and 30-day readmissions recomputed exactly.
- MapReduce gives the direct count, with or without a combiner, whatever the number of nodes.
- Apriori: supports and confidences identical to exhaustive counting, all frequent pairs found.
- k-means recovers clear groups, and PCA captures > 99 % of the variance on aligned data.
- Columns and partitions: same result as CSV while reading 0.2 % of the bytes; optimised Spark plan = naive plan; interrupted transaction has no effect, violated business rule refused, old version readable (time travel).
- Stream: every desaturation is alerted in under 15 s when capacity is sufficient, and the queue grows when it is not.

## Limitations

- **Entirely fictitious data**, generated in the browser; nothing is sent.
- **Simplified formats**: only the useful segments and resources are produced (PID, PV1, DG1, RXE, OBX; Patient, Encounter, Condition, MedicationRequest, Observation).
- **Identity**: a national identifier shared by the three sites is assumed. In reality, matching identities across institutions is a problem in itself.
- **Pseudonymisation**: demonstration salted hash. In production, an HMAC-SHA-256 is needed, with a key kept outside the warehouse.
- **Simulation**: the MapReduce distribution and the stream run in a single page, to show the principle, not to measure performance.
- **Use**: educational tool, not a certified health data warehouse (HDS, the French health data hosting certification).
