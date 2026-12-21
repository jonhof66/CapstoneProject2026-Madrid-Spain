# Data and Results: How LLMs Describe Madrid

This folder contains all inputs, intermediate tables, and results for the Capstone Project 2026 (Madrid, Spain). The project examines how large language models (LLMs) describe Madrid when they are asked to write from different personal perspectives, and how those descriptions compare with human-written texts about the city.

Each description is analysed through two "signatures":

- **Semantic signature:** what is said, measured with Jaccard overlap of extracted entities and cosine similarity of the texts.
- **Spatial signature:** where in Madrid the text is focused, shown with geocoded place mentions and kernel density (KDE) maps.

---

## Folder Structure

```
data/
├── human/                      Human-written reference texts
│   ├── descriptions/           Raw texts (.txt)
│   ├── place_names/            Extracted and geocoded place names per source
│   └── named_entities/         Extracted named entities per source
├── llm/                        LLM-generated texts
│   ├── descriptions/           All generated descriptions (.xlsx, one sheet per model)
│   ├── place_names/            Extracted and geocoded place names per model
│   └── named_entities/         Extracted named entities (all models)
└── results/
    ├── semantic_signature/
    │   ├── human/              Jaccard between human sources
    │   ├── human_human/        Cosine similarity between human sources
    │   ├── llm/                Similarity within the LLM outputs
    │   └── llm_human/          Similarity of LLM outputs to the human sources
    └── spatial_signature/
        ├── human/              KDE maps per human source
        └── llm/                KDE maps per model, configuration, and perspective
```

---

## 1. Input Data

### 1.1 Human Reference Texts (`human/descriptions/`)

| File | Source | Approx. words |
|---|---|---|
| `madrid_wikipedia.txt` | Wikipedia article on Madrid https://en.wikipedia.org/wiki/Madrid | 14,000  
| `madrid_wikivoyage.txt` | Wikivoyage travel guide for Madrid https://en.wikivoyage.org/wiki/Madrid | 10,400  
| `visit_madrid.txt` | Official city tourism content (Visit Madrid) https://www.visitmadrid.es/en | 2,400 
| `visit_metropolitana_madrid.txt` | Tourism content for the wider Madrid region (Visit Madrid -original) https://www.visitmadrid.es/donde-ir-comunidad-madrid/area-metropolitana-madrid | 8,300 
| `en_visit_metropolitana_madrid.txt` | English version of the regional text, translated with DeepL | 8,000 |
| `reddit1.txt`, `reddit2.txt` | Reddit threads ("What's it like to live in Madrid?", r/howislivingthere) https://www.reddit.com/r/howislivingthere/comments/1qb1hlt/whats_it_like_to_live_in_madrid/?solution=afe7820665a5e15dafe7820665a5e15d&js_challenge=1&jsc_token=2824be10929bdc604753c70a67a1c331db22d13d2f6c8e4150d4fc51b055b815&jsc_orig_r=; "How's life in Madrid?", r/howislivingthere) https://www.reddit.com/r/howislivingthere/comments/1kn2ekv/hows_life_in_madrid_spain/| 2,200 / 1,700 |
| `redditboth.txt` | Both Reddit threads combined, used in the analysis | 3,500 |

These five sources (Wikipedia, Wikivoyage, Visit Madrid, Metropolitana, Reddit) cover encyclopaedic, travel-guide, official marketing, regional, and resident-experience perspectives.

### 1.2 LLM-Generated Descriptions (`llm/descriptions/city_llm_generated_descriptions.xlsx`)

One worksheet per model and a `diccionary` sheet that documents the columns:

| Column | Meaning |
|---|---|
| `perspective` | The persona from the standardized prompt (see list below). |
| `temperature` | Temperature used in the API request, or `default`. |
| `reasoning_effort` | Reasoning effort used in the API request, or `default` / `none`. |
| `repetition` | Run number (1–5) under the same configuration. |
| `description` | The generated text. |

**Models and configurations (17 configurations (Gemini High was not produced because my IP address had been blocked for API access right up until the last session), 1,360 descriptions):**

| Model (sheet) | Configurations | Descriptions | Output token limit (from `diccionary`) |
|---|---|---|---|
| GPT-5.5 | temperature 0, 0.5, 1, 1.5 (no reasoning); reasoning low, medium, high, xhigh | 640 | 500 up to low, 750 medium, 1,000 from high |
| Claude Opus 4.8 | reasoning low, medium, high, xhigh | 320 | 1,000 |
| Gemini 3.5 Flash | reasoning minimal, low, medium | 240 | min. 500, otherwise 2,500 |
| Mistral Large 3 | default | 80 | 500 |
| Sonar Reasoning Pro | default | 80 | 500 |

Each configuration was run **5 times for each of 16 perspectives**:

- Household composition: single person; family of four with two children 
- student status: domestic student; international student
- Life stage: child (6–12); young adult (18–30); older adult (65+)
- Length of residence: first-time tourist; recent immigrant (< 5 years); long-term local resident
- Income level: low-, middle-, high-income resident
- Religious background: Christian, Muslim, Hindu resident

---

## 2. Extracted Entities

Two entity types are extracted from every text:

- **Place entities:** gegraphic locations such as districts, streets, squares, parks, stations, and venues.
- **Named entities:** people, organizations, institutions, brands, shops, restaurants, events, and named venues. Geographic entities are excluded.

### 2.1 Human Sources

`human/place_names/geocoded_<source>.csv`

| Column | Meaning |
|---|---|
| `place_name` | Place as extracted from the text |
| `count` | Number of mentions |
| `resolved_name` | Address returned by the geocoder (spacey) (empty if filled manual) |
| `latitude`, `longitude` | Coordinates (WGS 84) |
| `info` | Note on manual coordinates (partly in German) |

`human/named_entities/<source>n.csv`: columns `entity` and `type` (for example person, organization, park, or nickname).

The human texts were processed with the U:AI chatbot of the University of Vienna (GPT-5.5) using two prompts, one for places and one for named entities. The same chatbot then normalized the lists.

### 2.2 LLM Outputs

`llm/place_names/final<model>.csv` (`finalgpt`, `finalclaude`, `finalclaudexhigh`, `finalgemini`, `finalmistral`, `finalsonar`)

| Column | Meaning |
|---|---|
| `perspective`, `temperature`, `reasoning_effort` | Configuration of the generating run |
| `place_name`, `count` | Extracted place and mention count |
| `resolved_name`, `latitude`, `longitude` | Geocoding result |
| `hinweis` | Note on manual corrections (German, "note") |

`llm/named_entities/namedentities.csv`: one row per model × configuration × perspective × entity, with mention counts in `iteration_1` to `iteration_5`. The entity name is stored in the column `place_name`, which was kept for compatibility with the place tables.

Named entities were extracted automatically with a Python script that sends each description to GPT-5.5 through the University of Vienna Academic AI API. The code is in `Jaccard_Codes(1).ipynb`, and the workflow is described in the root `README.md`.

---

## 3. Normalization

Spelling variants, translations, articles ("the Prado"), and abbreviations were merged before the similarity metrics were computed. The documentation is in `results/semantic_signature/llm/cross_perspective_jaccard_index/LLM/Jaccard Lists LLM/`.

**Places (`places llm/`)**

| File | Contents |
|---|---|
| `my_jaccard_places_cleaned.csv` | Final cleaned place table (input for the Jaccard computation) |
| `name_mapping.csv` | `original` → `canonical` name mapping (238 rules) |
| `merge_log.csv` | Every row that was merged, with its original name |
| `deleted_rows.csv` | Removed rows that were not places (e.g., "Christ", "Mass.") |

**Named entities (`named entities/`)**

| File | Contents |
|---|---|
| `namedentities_normalized.csv` | Final normalized named-entity table |
| `merged.csv` | Applied mappings: original name, normalized name, basis, and affected rows |
| `vollstaendige_zuordnung.csv` | Complete mapping of all names, including unchanged ones (German: "complete mapping") |

The human place lists after normalization are in `results/semantic_signature/human/place entities/<source>(1).csv` (`standardized_name`, `count`).

---

## 4. Metrics

**Jaccard index** (entity overlap between two sets A and B):

\[ J(A,B) = \frac{|A \cap B|}{|A \cup B|} \]

The value ranges from 0, meaning no shared entities, to 1, meaning identical sets. Each text's set contains only unique entities, so mention counts do not affect the score.

**Cosine similarity** compares the texts as vectors. Values near 1 indicate very similar content and wording. The embedding method is not documented in this folder; see the analysis code or report.

**KDE (kernel density estimation)** turns geocoded mentions into a density surface over the Madrid municipal boundary. Hotspots show where a text concentrates its attention.

---

## 5. Results

### 5.1 Semantic Signature – Human vs. Human

| File | Contents |
|---|---|
| `human/place entities/jaccard_matrix.csv` | 5 × 5 Jaccard matrix of place sets |
| `human/place entities/jaccard_pairwise_details.csv` | Set sizes, intersection, union, and Jaccard per pair |
| `human/named_entities/2ne_jaccard_matrix.csv`, `2ne_jaccard_pairwise_details.csv` | Same for named entities |
| `human_human/cosine_human_human.csv`, `human_human_cosine.png` | 5 × 5 cosine matrix and heatmap |

Key observations:

- Overlap between human sources is low. The highest place Jaccard is Wikivoyage–Wikipedia (0.21), and most pairs are below 0.12.
- Metropolitana has almost no overlap with any source (≤ 0.007 for places) because it describes municipalities in the wider region, such as Valdemoro and Torrejón de Ardoz, rather than the city.
- Cosine similarity is much higher (0.44–0.77). The texts talk about Madrid in a similar way even when they mention different places.

### 5.2 Semantic Signature – Within the LLM Outputs (`llm/`)

| Path | Contents |
|---|---|
| `cross_perspective_jaccard_index/LLM/pe_jaccard_mean(1).csv` | Mean Jaccard across the 5 repetitions (10 pairs) for places, per model × configuration × perspective |
| `.../ne_jaccard_mean(1).csv` | Same for named entities |
| `.../merged_means.csv` | Both values side by side (`place_jaccard`, `named_jaccard`), 272 rows |
| `.../01_…png` to `17_…png`, `all_jaccard_charts.pdf` | One bar chart per configuration comparing places and named entities across the 16 perspectives |
| `coss_perspective_cosine_similarity/*.png` | One 16 × 16 heatmap per configuration: how similar the perspectives are to each other |
| `cross_configuration_cosine_similarity/*.png` | One heatmap per perspective: how similar the 17 configurations are to each other |

The Text Embeddings for the Cosine Similarity were done with the given text3 code.

The Jaccard values here measure **consistency**: how far repeated runs with the same prompt name the same entities. Mean values from `merged_means.csv` are:

| Model | Place Jaccard | Named-entity Jaccard |
|---|---|---|
| GPT-5.5 | 0.37 | 0.27 |
| Sonar Reasoning Pro | 0.36 | 0.26 |
| Claude Opus 4.8 | 0.32 | 0.36 |
| Gemini 3.5 Flash | 0.27 | 0.25 |
| Mistral Large 3 | 0.21 | 0.14 |

- **Temperature matters.** GPT-5.5 at temperature 0 is the most consistent configuration (0.58 places / 0.48 named entities). Consistency falls steadily as temperature rises (0.33 / 0.20 at 1.5).
- **Higher reasoning effort does not increase consistency.** For GPT-5.5 and Claude, low reasoning is as consistent as xhigh or more.
- **Perspective matters.** Families (0.42) and low-income residents (0.41) receive the most repeatable place lists. First-time tourists receive the least repeatable place lists (0.26) but the most repeatable named entities (0.44), probably because the same landmarks and museums recur.
- In the cosine heatmaps, perspectives are broadly similar. For GPT-5.5 at temperature 0, for example, values range from about 0.7 to 0.9, and the religious perspectives (Christian, Muslim, Hindu) and the first-time tourist differ most from the others.

### 5.3 Semantic Signature – LLM vs. Human (`llm_human/`)

| File | Contents |
|---|---|
| `cosine_ai_human_long.csv` | Long format: `metric`, `model`, `configuration`, `perspective`, `source`, `value` (cosine) |
| `jaccard_ai_human_long.csv` | Same structure with `metric` = `places` or `named_entities` |
| `cosine/`, `places/`, `named entities/` | One heatmap per perspective: 17 configurations × 5 human sources |

Mean values:

| Human source | Cosine | Place Jaccard | Named-entity Jaccard |
|---|---|---|---|
| Visit Madrid | 0.63 | 0.048 | 0.035 |
| Reddit | 0.62 | 0.050 | 0.013 |
| Wikivoyage | 0.59 | 0.027 | 0.018 |
| Wikipedia | 0.56 | 0.016 | 0.012 |
| Metropolitana | 0.41 | 0.000 | 0.001 |

- LLM texts are closest in tone and content to Visit Madrid and Reddit, the experience-oriented sources, and furthest from the regional Metropolitana text.
- Entity overlap with human texts is very small (≤ 0.05). Each generated text is short and names few entities, while the human texts are long, which mechanically lowers the Jaccard value.
- Across models, cosine similarity is close (0.54–0.58). Claude Opus 4.8 has the highest entity overlap with human sources (places 0.040).
- Across perspectives, Hindu (0.49) and Muslim (0.52) residents are least similar to the human texts, while young adults (0.60) and middle-income residents (0.59) are most similar.

### 5.4 Spatial Signature (`spatial_signature/`)

KDE maps of geocoded place mentions over the City of Madrid boundary. Yellow points are extracted places, the point size reflects mention frequency, and the colour scale shows relative density.

| Folder | Maps |
|---|---|
| `human/` | One map per human source (`wikipedia`, `wikivoyage`, `visitmadrid`, `xmetrop`, `xredditboth`, plus `x…` variants for Visit Madrid and Wikivoyage) The X Versions represent alternative colorscale versions for easier readable results |
| `llm/gpt/` | 64 maps: temperature 0, 0.5, 1, 1.5 × 16 perspectives |
| `llm/claude/` | 64 maps: reasoning low, medium, high, xhigh × 16 perspectives |
| `llm/gemini/` | 48 maps: reasoning minimal, low, medium × 16 perspectives |
| `llm/mistral/`, `llm/sonar/` | 16 maps each (default configuration) |

File naming: `kde_madrid_<temp_X_Y | reasoning_LEVEL>_perspective_<perspective>.png`.

Read the maps by comparing where the hotspots fall. The human sources concentrate strongly on the historic centre (Sol, Plaza Mayor, Palacio Real, Prado, Retiro). The perspective maps show whether a persona, such as a low-income resident or a family, moves the model's attention towards other districts.

---

## 6. Code

`results/semantic_signature/llm/cross_perspective_jaccard_index/LLM/Jaccard_Codes(1).ipynb` contains:

1. **BaseCode:** pairwise Jaccard across the 5 iterations for each model × configuration × perspective, and their mean.
2. **BaseCode with file export:** the same calculation, saved as `jaccard_pairwise.csv` and `jaccard_mean.csv`.
3. **Named-entity extraction:** API calls to GPT-5.5 (University of Vienna Academic AI), with caching and parallel requests. Add your own `CLIENT_ID` and `CLIENT_SECRET`; credentials are intentionally left empty.
4. **Visualization:** matches the place and named-entity means and produces the bar charts and combined PDF.

---

## 7. Notes and Limitations

- **Geocoding:** Coordinates were obtained automatically and corrected manually where needed. Generic terms such as "Metro" or "Fair" may be resolved to a specific address that does not reflect the intended meaning.
- **LLM-based extraction:** Entities were extracted and partly normalized by an LLM (GPT-5.5). Results can contain omissions or misclassifications, and ambiguous cases were resolved with the most likely interpretation.
- **Text length:** Human texts are much longer than generated texts, which limits how directly their Jaccard values can be compared.











## LLM Jaccard Index - Workflow and Division of Tasks (Codes in Jaccard_Codes)

### 1. Entity Extraction

The project author ran a Python script that submitted each description to an LLM through the University of Vienna Academic AI API.

The extraction model was configured as `gpt-5.5`.

The prompt excluded geographic entities such as cities, countries, neighborhoods, and streets, while retaining people, organizations, institutions, brands, and named venues. Repeated mentions were retained for frequency counting.

The script aggregated the results into CSV tables and cached completed requests so interrupted runs could resume. The Jaccard Statistics then were computed with the given `JaccardIndex_BaseCode`.

### 2. Entity Normalization — Performed by GPT-5.5

Perplexity reviewed the named-entity table for spelling variants, abbreviations, translations, and different names referring to the same entity.

Selected ambiguous candidates were researched through web searches. Where an entity could not be identified with certainty, the most likely interpretation was applied and documented as an assumption.

The normalization and aggregation were applied using Python. Rows were merged only when `model`, `configuration`, `perspective`, and the normalized entity name matched. Counts were added separately for each repetition. Find the exact process in the documentation csv's (CSV's Jaccard)

### 3. CSV Files

| File / Table | Contents |
|---|---|
| Entity frequency tables | One row per entity, model, configuration, and perspective, with mention counts in `iteration_1`–`iteration_5`. |
| Applied normalization mapping | Original names, normalized names, the basis for each change, and the number of affected rows. |
| Complete normalization mapping | All original names, including unchanged entries. |
| `pe_jaccard_mean.csv` | Precomputed mean Jaccard similarities for place entities. |
| `ne_jaccard_mean.csv` | Precomputed mean Jaccard similarities for named entities. |
| `merged_means.csv` | The two sets of mean values matched by model, configuration, and perspective. |

The column `place_name` is retained in both entity frequency tables, including the named-entity table.

### 4. Visualization

Perplexity provided the Python code for matching the two mean-value tables and creating the charts. The project author executed the code locally.

The script:

- Standardizes model names and configuration labels.
- Matches existing means by model, configuration, and perspective.
- Checks for duplicate keys and unmatched rows.
- Creates grouped bar charts comparing places and named entities.
- Exports individual PNG charts, a combined PDF, and the matched CSV table.

## Human Data - Text Jaccard Index

### 1. Entity Extraction

The Texts were uploaded to the U:AI Chatbot (gpt-5.5), which than following the prompts "Find all place entities and give them back in csv format" & "find all named entities, exclude geographic entities such as cities, countries, neighborhoods, and streets, while retaining people, organizations, institutions, brands, and named venues." generated two lists (One for places, one for names) for each Text. 

Afterwards the lists were normalized by the same chatbot.
