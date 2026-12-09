# Reproducibility Information

This repository provides the core implementation and experimental configuration for:

**Semantic Interoperability for Schemaless NoSQL Databases**

The public implementation is a lightweight in-memory demonstration of the framework. The companion runner documented below supports new profiling and vocabulary-alignment evaluations. Exact reproduction of the revised manuscript requires the original experimental inputs, finalized annotations, configuration and implementation revision; the smoke test alone does not reproduce the reported tables.

---

## Repository contents

| File / Folder | Purpose |
|---|---|
| `implementation` | Core framework and four-document smoke test |
| `run_experiments.py` | Companion command-line runner for profiling, linking coverage, vocabulary alignment, confidence intervals and similarity-threshold sweeps |
| `gold_standard.json` | Legacy E-Commerce field-to-URI reference annotations |
| `requirements.txt` | Python dependencies |
| `experiment_config.json` | Experimental settings (model, thresholds, dataset sizes) |
| `results/` | Output folder for generated results |

---

## System requirements

| Component | Requirement |
|---|---|
| Python | 3.9 or later |
| RAM | 8 GB minimum (16 GB recommended for 100K-document runs) |
| Disk | Allow sufficient space for the model, downloaded archives, extracted datasets and generated results; the full arXiv archive can require substantially more than 2 GB |
| OS | Linux, macOS, or Windows |

---

## Step-by-step setup

### 1. Clone the repository

```bash
git clone https://github.com/saadbelefqih/Toward-Interoperable-NoSQL-Databases.git
cd Toward-Interoperable-NoSQL-Databases
```

### 2. (Recommended) Create a virtual environment

```bash
python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The first run will automatically download the `all-MiniLM-L6-v2` model (~80 MB) from HuggingFace. An internet connection is required for dependency installation, the initial model download and dataset downloads. Subsequent model loading can use the local cache.

### 4. Run the framework smoke test

```bash
python implementation
```

Expected output:

```
============================================================
Semantic Enrichment Framework — smoke test
============================================================
  Initialising ontology index …
  Ontology index ready (40 terms).

  Inserted 4 documents into 'ecom' collection.
    Profiling: 4 docs in 0.XXXs
  Schema changes detected: True
  Context registered: 1
  ...
============================================================
Smoke test completed successfully.
============================================================
```

If this output appears with no errors, the framework is correctly installed and operational.

---

## Datasets

The paper evaluates the framework on three datasets:

### 1. E-Commerce (synthetic)

The smoke test includes four illustrative E-Commerce documents. The full synthetic dataset used in the paper requires the original data-generation script or the exported original collections. A separate demonstration generator is provided by the companion runner; its output is not the paper dataset.

### Kaggle API credentials (needed for datasets 2 and 3)

Install the Kaggle CLI with `python -m pip install kaggle` before configuring authentication. The CLI must be authenticated with a token linked to your Kaggle account.

1. Sign in at https://www.kaggle.com and open https://www.kaggle.com/settings/api.
2. Generate an API token and copy it. Treat it like a password and never commit it to the repository.
3. Make the token available to the CLI in one of the following ways:
   - **Environment variable (Linux / macOS):** `export KAGGLE_API_TOKEN=<your-token>`
   - **Environment variable (Windows PowerShell):** `$env:KAGGLE_API_TOKEN="<your-token>"`
   - **Token file:** save the token in `~/.kaggle/access_token`
   - **Interactive login:** run `kaggle auth login`
   - **Legacy credentials file:** click "Create Legacy API Key" on the same page and place the downloaded `kaggle.json` in `~/.kaggle/kaggle.json` (Windows: `C:\Users\<username>\.kaggle\kaggle.json`). On Linux / macOS, restrict access with `chmod 600 ~/.kaggle/kaggle.json`.
4. Check the configuration: `kaggle datasets list -s arxiv` should list datasets without an authentication error.

### 2. IoT Telemetry (public, Kaggle)

- **Source:** Environmental Sensor Telemetry Data
- **URL:** https://www.kaggle.com/datasets/garystafford/environmental-sensor-data-132k
- **Download:** requires a free Kaggle account and the API credentials configured above. Use the Kaggle CLI:

```bash
kaggle datasets download -d garystafford/environmental-sensor-data-132k -p data/iot --unzip
```

### 3. Scientific Publications (public, Kaggle)

- **Source:** arXiv Dataset (Cornell University)
- **URL:** https://www.kaggle.com/datasets/Cornell-University/arxiv
- **Download:**

```bash
kaggle datasets download -d Cornell-University/arxiv -p data/arxiv --unzip
```

The original profiling experiments use 1K, 10K and 100K documents. The companion runner processes independent prefixes of an input file. This is a documented new sampling rule, not a verified reconstruction of the original sampling procedure. Use the archived original inputs and sampling rule to reproduce the paper.

The revised semantic mapping evaluation additionally uses Beijing Multi-Site Air Quality, openSenseMap and OpenAlex. The corresponding sources are https://archive.ics.uci.edu/dataset/501/beijingmultisiteairqualitydata, https://docs.opensensemap.org/ and https://help.openalex.org/data/works/. The exact extracted records, source versions, and finalized reference annotations used for these collections must be archived for reproducibility; downloading the latest datasets does not establish an identical input.

---

## Experimental protocol

The paper describes schema profiling, structural change detection, vocabulary alignment, context registration, document-to-context mapping and JSON-LD reconstruction. The public smoke test demonstrates these operations on a small fixture. The companion runner evaluates the following independently:

1. Schema profiling: extract attribute paths, prevalence and dominant types using the public `SchemaProfiler`.
2. Vocabulary alignment: normalize and encode attribute paths with the public SBERT model and ontology index, and accept the best candidate at or above the specified similarity threshold.
3. Evaluate binary mapping acceptance against the fixed reference inventory (mappable versus unmappable). Record the candidate URI and exact-URI accuracy separately.
4. Compute Wilson 95% confidence intervals for precision, recall and accuracy and 10,000 percentile bootstrap draws for F1, using seed 42 by default. These are attribute-level estimates under an independence assumption.
5. Optionally compare TF-IDF cosine similarity, token-set Jaccard similarity and normalized Levenshtein similarity using explicitly supplied thresholds. The companion baseline definitions are documented below; use the original baseline implementation and thresholds for exact replication.
6. Report ontology linking coverage and profiling time, Python peak allocated memory and throughput. These timing and memory measurements are new runs, not stored paper values.

The public implementation does not yet implement the revised prevalence-threshold change detector or preserve all historical document-to-context associations. The revised schema evolution and traceability protocol therefore requires the original updated implementation and transition fixtures (see below).

---

## Running the experiments

Place `run_experiments.py` in the repository root alongside `implementation`. Run commands from that directory after installing the dependencies. The runner loads the existing extensionless `implementation` file; it does not replace it. The public `experiment_config.json` is a configuration record, not a script; runner options are supplied explicitly through the CLI.

```bash
python run_experiments.py --help
python run_experiments.py profile --help
python run_experiments.py mapping --help
```

### 1. Prepare the inputs

**Synthetic E-Commerce.** Export the original users, products and orders collections to JSON Lines (one JSON object per line) using the original generator or archived dataset. Preserve the original collection membership, size definition, seed, record order, and schema variants. If the original experiments combined collections, export the same combined input. The public smoke test cannot generate the original 100K-document dataset.

For a separate, clearly labeled demonstration, the following command generates 100K new deterministic records. It is intended to exercise the runner and must not be used as the original experimental input:

```bash
python run_experiments.py demo-data --seed 42 --size 100000 --output data/demo/ecommerce.jsonl
```

**IoT and arXiv.** Download the files as described in the Datasets section. The runner accepts CSV, JSON Lines and JSON arrays. For a CSV, columns are parsed with pandas and missing values converted to JSON null. arXiv's JSON Lines file can retain its `.json` extension. The runner takes the first N records in the supplied order for each requested size. No random selection or record duplication is performed. For exact replication, use the original converted JSON documents (including their original types), fixed dataset snapshots and original sampling procedure.

### 2. Run schema profiling and optional linking coverage

Run one size on the new demonstration dataset:

```bash
python run_experiments.py profile --input data/demo/ecommerce.jsonl --collection ecommerce_demo --sizes 1000 --output results/demo_profile
```

Run all three sizes on that same input, including linking coverage:

```bash
python run_experiments.py profile --input data/demo/ecommerce.jsonl --collection ecommerce_demo --sizes 1000 10000 100000 --link --threshold 0.75 --output results/demo_profile
```

For the public datasets, the following commands use their commonly distributed filenames; check the downloaded filenames before execution. If the file has a different name, use its actual path.

```bash
python run_experiments.py profile --input data/iot/iot_telemetry_data.csv --collection iot_telemetry --sizes 1000 10000 100000 --link --output results/iot_profile
python run_experiments.py profile --input data/arxiv/arxiv-metadata-oai-snapshot.json --collection scientific_publications --sizes 1000 10000 100000 --link --output results/arxiv_profile
```

Use the same `profile` command with the original E-Commerce JSON Lines input when available. Execute each original collection separately if that was the experimental unit; do not aggregate different collection sizes or replace missing records with demonstration data.

Each size uses a fresh in-memory store. Profiling time is measured independently of memory tracing; memory is measured with `tracemalloc` and represents peak Python allocations during profiling, not total process RSS or GPU usage. Throughput is document count divided by elapsed profiling time. Linking coverage excludes internal paths beginning with `_`, matching the public context generator's exclusion rule. The optional `--link` stage runs outside the profiling timer.

### 3. Run vocabulary alignment and similarity-threshold sensitivity

The public legacy reference file can be evaluated immediately:

```bash
python run_experiments.py mapping --gold gold_standard.json --thresholds 0.65 0.70 0.75 0.80 0.85 --seed 42 --output results/legacy_mapping
```

This command selects `base_fields` and `evolution_fields` from the legacy E-Commerce reference file and excludes separate negative-test and field-variation groups. Negative annotations within the selected groups remain included. It does not assert that the legacy labels match the revised gold standard.

For the revised paper, prepare an audited CSV named `data/gold_standard_revised.csv` with the header:

```csv
dataset,collection,field,expected_uri
```

Each row is one independently identified field-level evaluation instance. Use the original attribute path and exact reference URI; leave `expected_uri` empty for an unmappable attribute. The finalized inventory should contain the 52 E-Commerce, 48 IoT Telemetry and 64 Scientific Publications instances used in the revised paper. Do not fill missing labels with guesses or predictions.

Once this original file has been supplied, run:

```bash
python run_experiments.py mapping --gold data/gold_standard_revised.csv --thresholds 0.65 0.70 0.75 0.80 0.85 --seed 42 --output results/revised_mapping
```

The runner uses the public ontology index and actual model scores; it never substitutes reported metrics. It reports dataset-level confusion matrices, binary precision, recall, F1 and accuracy, exact-URI accuracy as a separate metric, and linking coverage. Macro-averages are arithmetic means of the unrounded dataset-level metrics. F1 is computed per dataset before averaging. The same fixed inventory is used at every threshold.

### 4. Run the lexical baselines

Use the `--baseline-thresholds` option with the three actual thresholds, in TF-IDF, Jaccard and Levenshtein order. The following interactive command prompts for those values instead of inventing them (Bash):

```bash
read -r -p 'Enter TF-IDF, Jaccard and Levenshtein thresholds separated by spaces: ' TFIDF JACCARD LEVENSHTEIN
python run_experiments.py mapping --gold data/gold_standard_revised.csv --thresholds 0.75 --baseline-thresholds "$TFIDF" "$JACCARD" "$LEVENSHTEIN" --seed 42 --output results/revised_baselines
```

The companion baseline implementation fits a word TF-IDF vectorizer on normalized ontology labels, computes token-set Jaccard similarity, and computes Levenshtein similarity as one minus edit distance divided by the maximum string length. It applies the same normalization to query and ontology labels, chooses the highest-scoring candidate and accepts scores at or above each specified threshold. Verify these definitions and the actual thresholds against the original experimental code before treating the results as a replication of Table VI. Without `--baseline-thresholds`, only SBERT is evaluated.

### 5. Locate the generated results

All commands write to their specified `--output` directories. These filenames are implemented by the companion runner:

| Output file | Corresponding evaluation |
|---|---|
| `mapping_predictions.csv` | Field-level scores, candidate URIs, accepted URIs and binary confusion categories |
| `mapping_metrics.csv` | Dataset-level semantic mapping and optional baseline metrics, counts and confidence intervals (Tables V and VI) |
| `mapping_macro_metrics.csv` | Macro-averaged metrics and linking coverage, including similarity-threshold results (Table IX) |
| `profiling_metrics.csv` | Profiling time, Python allocated memory, throughput and optional linking coverage (Figures V and VI, subject to matching the original input and measurement definitions) |
| `fingerprint_1000.json`, `fingerprint_10000.json`, `fingerprint_100000.json` | Structural fingerprints for the requested document sizes |
| `mappings_1000.json`, `mappings_10000.json`, `mappings_100000.json` | Per-path vocabulary predictions when `--link` is used |
| `run_metadata.json` | Command parameters, platform, Python version and SHA-256 hashes of the implementation and input file |

Record the dependency versions, model revision and repository commit alongside each run:

```bash
python -m pip freeze > results/environment.txt
git rev-parse HEAD > results/repository_commit.txt
```

### 6. Schema evolution, traceability and prevalence-threshold evaluation

The revised paper evaluates 378 transitions across 42 runs and uses prevalence thresholds of 0.05, 0.10, 0.15, 0.20 and 0.25. To reproduce Tables VII, VIII and X, the repository must include the original 10-batch scenarios for each run, reference transition labels, the actual prevalence-threshold implementation, expected version-generation events and the historical document-context resolution test inputs and outputs. The public detector currently considers added/removed paths and dominant-type changes; it does not compare prevalence differences. Its mapping update procedure can also replace previous associations. The companion runner does not simulate or claim to reproduce these experiments. Publish the original updated code and fixtures, including its actual execution commands, before claiming full reproducibility of these tables.

The paired E-Commerce annotation file used for Cohen's kappa must likewise be archived separately from the legacy gold standard, along with the exact evaluation inventory and annotation reconciliation procedure.

### 7. Compare with the paper

Compare newly generated field-level predictions, confusion counts and dataset-level metrics with the reported values only after confirming that the implementation, ontology index, annotations, original data and measurement methods match. The reference environment is the Intel Core i7-6700 CPU (3.40 GHz) with 16 GB RAM, in single-machine mode. Execution time and memory are hardware- and software-dependent; a full-run duration has not been measured for the companion runner. No fixed runtime or exact numerical match is promised.

---

## Gold-standard annotation file
 
The public legacy E-Commerce reference mappings are stored in **`gold_standard.json`** at the root of this repository. This file is not the full revised 164-attribute cross-domain inventory or the independent paired annotation file.
 
The legacy file is described as containing 73 annotated entries across three collections (users,
products, orders), covering base fields, schema evolution fields, negative
test cases, and field name variation cases. The legacy entries record:
 
- `field` — the exact attribute name as it appears in the generated documents
- `expected_uri` — the ontology URI the framework should map it to (`null` for unmappable fields)
- `expected_type` — the XSD datatype inferred from representative values
- `category` — `positive`, `medium`, `negative`, or `evolution`
- `note` — the mapping rationale
All entries are traceable to three source locations in the original notebook:
`GroundTruthGenerator.schema_org_mappings`, `GROUND_TRUTH`, and
`GROUND_TRUTH_EVOLUTION`.
 
---

## Known issues fixed in this version

| Issue | Description | Fix applied |
|---|---|---|
| `NameError: name 'Dict' is not defined` | The original file was missing all `typing` and standard-library imports | Added complete import block at the top of the file |
| `NameError: name 'InMemoryDatabase' is not defined` | Module-level test code referenced `dbTest` before any database class was defined | Moved all class definitions before any instantiation code; removed stale test code |
| `NameError: name 'main' is not defined` | The file ended with `if __name__ == '__main__': main()` but `main()` was never defined | Implemented a complete `main()` function |
| `AttributeError: 'InMemoryDatabase' has no method 'delete_one'` | `DataStorage.delete_document` called `db.delete_one()` which was missing | Added `delete_one()` and `update_many()` to `InMemoryDatabase` |
| FAISS cosine miscalibration | Embeddings were not L2-normalised before being added to `IndexFlatIP`, causing inner products instead of cosine scores | Added per-row normalisation in both `_init_ontology_index` and `_reload_index` |
| `_reload_index` normalisation error | Applied `np.linalg.norm` to a Python list instead of a 2-D numpy array, dividing all vectors by one scalar | Stacked embeddings with `np.vstack` before computing per-row norms |

---

## Contact

For questions about the implementation or the experimental setup, please open an issue in this repository.
