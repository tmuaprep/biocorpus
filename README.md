# biocorpus

A 3D bioluminescent particle atlas of the human body. Click any region (brain subregions, heart, lungs, muscle, joints, gut, liver and so on) to see PubMed-backed compounds for it: nootropics, micronutrients, amino acids, peptides, botanicals and ergogenics.

**Live site:** https://tmuaprep.github.io/biocorpus/

## What's inside

- **Rendering:** raw WebGL2 with custom GLSL shaders and no libraries. It draws about 100k GPU particles and about 2,000 nerve and vessel filaments with travelling signal pulses, plus a 3-level bloom pass.
- **Three GPU-morphed forms:** `Anatomy`, `Shells` (an evidence wheel with meta-analyses at the core, then RCTs, then clinical and preclinical studies) and `Constellation` (a star-map of a region or compound with its pathways and PMIDs).
- **Four palettes:** Phosphor, Semantic, Heatmap and Starlight.
- **Seed data:** a real NCBI E-utilities harvest (esearch and efetch XML). It covers compound × region queries with meta-analysis, RCT and human filters, plus an RCT and meta-analysis sweep of every region. Each record is parsed for PublicationType, MeSH Humans/Animals, ChemicalList substances, dose strings and outcome keywords.
- **Live scraping:** the Harvester and "Scrape latest PubMed" call E-utilities straight from your browser at 3 req/s. Add a free NCBI API key in the Harvester for 10 req/s. New papers link to compounds and spawn particles on the body as they arrive.
- **Abstracts:** fetched from PubMed on demand. They are not stored in the repo.

## Files

- `index.html`: the whole app (markup, styles, engine, UI)
- `data/core.json`: ontology (18 regions, compounds), PubMed counts, compound × region links
- `data/papers-*.json`: paper records `[title, journal, year, type, chemicals, doses, outcomeBits, pathwayBits, hasAbstract]`

Type codes: `M` meta-analysis or systematic review, `R` randomized controlled trial, `C` clinical trial, `O` observational, `H` other human study, `V` review, `P` preclinical.

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Research and educational literature explorer only. This is not medical advice. Paper metadata comes from PubMed (NCBI, U.S. National Library of Medicine).
