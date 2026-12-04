# biocorpus

A 3D bioluminescent particle atlas of the human body. Click any region (brain subregions, heart, lungs, muscle, joints, gut, liver and so on) to see PubMed-backed compounds for it: nootropics, micronutrients, amino acids, peptides, botanicals and ergogenics.

**Live site:** https://tmuaprep.github.io/biocorpus/

## What's inside

- **Rendering:** raw WebGL2 with custom GLSL shaders and no libraries. It draws about 100k GPU particles and about 2,000 nerve and vessel filaments with travelling signal pulses, plus a 3-level bloom pass.
- **Nine GPU-morphed forms of the same particle cloud:**
  - Atlas forms: `Anatomy` (with Muscles, Nervous, Skeleton, Vascular and Organs layers, viewed from the front, back or side), `Shells` (an evidence wheel), `Constellation` (a star-map of a region or compound) and `Clusters` (one cluster per body system).
  - Paper forms, where every particle is one indexed PubMed paper: `Wheel` (a polar timeline, with groups as wedges and publication year as the radius), `Ribbon` (a stream through time), `Grid` (small multiples of year against evidence), `Spheres` (groups sized by paper count) and `Helix` (a human-evidence strand and a preclinical strand, with meta-analyses bridging the two).
- **Arrange panel (table builder):** group by body system, region, compound class, compound, study design, outcome, pathway or publication period. Order by count, name, evidence or recency, colour by group, system, design, year or evidence, size by evidence, design or recency, and show or hide groups individually. Six presets, breadcrumb drill-down, and click any label to drill in. Click any particle to open that paper.
- **Sculpted muscular system:** about 25 muscles per side, each with a convex belly, directional lighting, striated fibres and pale tendons.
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
