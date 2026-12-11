# FoldSeek-TaxoViz (Foldseek Taxonomy Visualizer)

**FoldSeek-TaxoViz** is an interactive, browser-based taxonomic tree explorer and evolutionary affinity analyzer for [Foldseek](https://github.com/steineggerlab/foldseek) structure searches. Built as a single zero-dependency HTML/D3.js application, it pairs Foldseek `taxonomyreport` hierarchies with per-hit `.m8` / `.tsv` outputs for real-time E-value and query coverage filtering, cross-domain Mann–Whitney U hypothesis testing, clade-aware FASTA extraction, and Adobe Illustrator-ready vector export.

## Features

### Two-Stage Foldseek Data Integration
- **Taxonomic Hierarchy (`Open Report`):** Parses Foldseek Kraken-style `taxonomyreport` files (`.tsv`, `.txt`, `.tab`, `.m8`) with automatic clade hit aggregation and optional compaction of unbranched intermediate nodes.
- **Hit-Level Annotation (`Open Hits`):** Maps individual Foldseek hits onto the taxonomy tree by TaxID, propagating and sorting best E-values and bit scores across both expanded and collapsed clades.
- **Drag-and-Drop Auto-Detection:** Drop either file directly onto the canvas; tab-separated files with 13 or more columns are automatically routed as hit tables.

### Tree Layouts & Visual Modes
- **Three Tree Geometries:** Switch seamlessly between **Rectangular**, **Circular** (cluster dendrogram), and **Radial / Unrooted** layouts.
- **Dual Color Modes:**
  - **Domain:** Color-codes lineages across *Eukaryota* (blue), *Bacteria* (green), *Archaea* (amber), *Viruses* (red), and *Root / Other* (slate).
  - **Best E-value:** Continuous heatmap gradient from `E = 0` / strongest structural match (red) through amber and emerald to weak matches (blue), automatically dimming taxa without passing hits.
- **Anchor-Pinned Navigation:** Collapsing, expanding, or hiding clades preserves your zoom level and pins the target node to its exact pre-click screen coordinates.

### Interactive Filtering & Pruning
- **Live E-value Cutoff (`E-val ≤`):** Logarithmic slider (`10^x`, including exact `E = 0` at the lower bound) synchronized with a text field supporting scientific notation (`1e-20`), decimals (`0.001`), `0`, or `All`.
- **Query Coverage Filter (`Min Cov%`):** Synchronized slider and numeric input (`0–100%`) computed from alignment span `((qend - qstart + 1) / qlen) × 100`.
- **Rank-Level Collapse:** Collapse the entire tree to *Superkingdom*, *Kingdom*, *Phylum*, *Class*, *Order*, *Family*, *Genus*, or *Species* (large trees automatically default to *Order* or *Family* on initial load).
- **Clade Hiding & Reset:** Prune unwanted or contaminant clades interactively and restore them at any time.

### Domain Summary, Cross-Domain Affinity & FASTA Export (`Stats Panel`)
- **Domain Breakdown Table:** Displays visible passing hit counts (`%`), stacked proportion bar, best E-value, median E-value, and median bit score with interquartile range (`Q1–Q3`).
- **Step 1 — Positive Control (Home Domain):** Automatically detects the query's native domain (*Eukaryota*, *Archaea*, or *Bacteria*) from `E = 0` / top-scoring hits (or allows manual selection) and flags cases where the #1 hit falls outside the selected home domain (e.g., due to missing self-structures or horizontal gene transfer).
- **Step 2 — Remaining-Two Outgroup Comparison:** Runs a two-sided, continuity- and tie-corrected **Mann–Whitney U test** on bit scores between the two non-home canonical domains (`n ≥ 2` per group), reporting `U`, directional win probability `P(Domain A > Domain B)`, two-sided `p`-value, and an automated statistical affinity verdict (`α = 0.05`).
- **Clade-Aware FASTA Extraction:** Export deduplicated `.fasta` files (`Top 5 FASTA` / `Download .FASTA`) configurable by **Top N** (`1–500`), **Scope** (*overall visible tree*, *per visible leaf/collapsed clade*, or *per visible domain*), and **Sequence** (*full target sequence* or *ungapped aligned region*), with rich metadata headers (`rank`, `taxid`, `organism`, `domain`, `visible_point`, `evalue`, `bits`, `qcov`).

### Adobe Illustrator-Optimized SVG Export
- **Publication Vector Output (`Export SVG`):** Generates a standalone `<report>_taxonomy_tree.svg` built with explicit XML presentation attributes (no CSS `<style>` blocks), explicit `fill="none"` branch paths, pure ASCII `Arial` typography, and vector polygon collapse arrows—opening cleanly in Adobe Illustrator with zero missing-glyph or stylesheet warnings.
- **Structured Layers:** Organizes elements into `Background`, `Header`, `Tree_Branches`, `Tree_Nodes`, and `Legend_and_Statistics` (complete with embedded color scales, domain breakdown table, and Mann–Whitney U results).

## Generating Compatible Foldseek Inputs
To unlock all filtering, statistical, and FASTA export features, generate both a taxonomyreport and a custom-formatted .m8 hit table from your Foldseek search:

1. Run Foldseek easy-search with taxonomy and sequence columns
foldseek easy-search query.pdb targetDB results.m8 tmp --format-output "query,target,fident,alnlen,mismatch,gapopen,qstart,qend,tstart,tend,prob,evalue,bits,qlen,tlen,qaln,taln,tseq,taxid,taxname"

2. Generate the Kraken-style taxonomy report (via Foldseek taxonomy workflow)
foldseek createdb query.pdb queryDB
foldseek taxonomy queryDB targetDB taxResult tmp
foldseek taxonomyreport targetDB taxResult report.tsv

Alternatively, you can use the Foldseek server and download the report whcih contains m8 files and taxonomy report.

## Action,Control
- **Load taxonomy report or hits** "Click Open Report/Open Hits, or drag & drop onto canvas"
- **Pan canvas** Left-click + Drag
- **Zoom in/out** Scroll wheel (0.05x – 8x) or click Fit
- **Collapse/Expand clade,Left-click internal or collapsed node
- **Hide clade** Right-click or Shift + Left-click any non-root node
- **Download clade FASTA** Alt + Left-click any node with passing hits
- **Inspect node & top hits** Hover over any node

## References
1. Foldseek: van Kempen, M., Kim, S. S., Tumescheit, C., Mirdita, M., Lee, J., Gilchrist, C. L. M., Söding, J., & Steinegger, M. (2024). Fast and accurate protein structure search with Foldseek. Nature Biotechnology, 42, 243–246. https://doi.org/10.1038/s41587-023-01773-0
2. Kraken Taxonomy Report Format: Wood, D. E., Lu, J., & Langmead, B. (2019). Improved metagenomic analysis with Kraken 2. Genome Biology, 20, 257. https://doi.org/10.1186/s13059-019-1891-0
3. Mann–Whitney U Test: Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is stochastically larger than the other. The Annals of Mathematical Statistics, 18(1), 50–60. https://doi.org/10.1214/aoms/1177730491
4. D3.js Visualization Engine: Bostock, M., Ogievetsky, V., & Heer, J. (2011). D3: Data-Driven Documents. IEEE Transactions on Visualization and Computer Graphics, 17(12), 2301–2309. https://doi.org/10.1109/TVCG.2011.185

## License
This project is open source and available under the [MIT License](LICENSE).