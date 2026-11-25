# Data dictionary: Table_2.csv (Supplementary File 2, Resistome sequencing sample metadata)

Source study: Doster et al., *Evaluating the effects of antimicrobial drug use on the ecology of antimicrobial resistance and microbial community structure in beef feedlot cattle* (Front. Microbiol., 2022).

## File layout

- One row per sequenced fecal sample: **192 rows x 38 columns**.
- **Row 1 is a title** ("Supplementary File 2) Resistome sequencing sample metadata."). The real header is row 2. Read with `pd.read_csv("Table_2.csv", skiprows=1)`.
- `ID` is unique and matches the 192 column headers of Table_4.csv exactly. Join on `ID`, not on column position (Table 4's columns are in a different order).
- Only column with blanks: `PEN.ID_num` (98 blank, all of them pen samples).

## Sample design (verified)

| Group | n | ID prefix | Notes |
|---|---|---|---|
| Individual - 1st time point | 47 | IA | Fecal sample from one animal, at arrival/initial processing |
| Individual - 2nd time point | 47 | IE | Same animals, at later re-handling |
| Pen - 1st time point | 43 | PA | Composite pen-floor sample, after pen occupancy |
| Pen - 2nd time point | 45 | PE | Composite pen-floor sample, around re-handling |
| Pen - 3rd time point | 10 | PS | Composite pen-floor sample, just before slaughter (pens only) |

Prefix-to-group mapping is exact in the data. The letter meanings (A = arrival, E = later/end, S = slaughter) are inferred from that mapping.

Units used throughout: **ADD = animal defined daily dose** (a standardised measure of drug exposure). **DOF = days on feed.** **AMR = antimicrobial resistance.**

## Columns (in file order)

Status key: **Confirmed** = checked against the data and/or paper; **Inferred** = reasonable reading, not stated anywhere; **Open** = needs confirmation from the authors.

| # | Column | Type | Description | Observed values | Status |
|---|---|---|---|---|---|
| 1 | `ID` | string | Unique sample ID. Links to Table 4 column headers. | e.g. IA13, PE34, PS1 | Confirmed |
| 2 | `Group` | string | Sample type combined with sampling time. | 5 values (see design table) | Confirmed |
| 3 | `AMR_seq_pool` | string | Sequencing pool/batch for the AMR target-enriched run. | Pool 1 (84), 4 (46), 3 (40), 2 (19), 6 (3). No Pool 5. Pool 3 = individuals only; Pool 4 = pens only. | Confirmed (batch meaning inferred) |
| 4 | `microbiome_seq_pool` | string | Sequencing pool/batch for the 16S microbiome run. | Pool 6 (98, all pens); Pool 1 (71), 2 (18), 3 (3), 5 (2) = individuals only | Confirmed (batch meaning inferred) |
| 5 | `Group_num` | int | Numeric index within a group. **Not a reliable pairing key**: it is inconsistent across samples that share a `Pair_ID`. | 1 to 60 | Open |
| 6 | `Sample_type` | string | Individual animal vs composite pen-floor sample. | Individual (94), Pen (98) | Confirmed |
| 7 | `Time` | string | Sampling stage. 1st = arrival (individual) or soon after pen occupancy; 2nd = re-handling; 3rd = before slaughter (pens only). | 1st (90), 2nd (92), 3rd (10) | Confirmed (from paper) |
| 8 | `AMR_raw_paired_reads` | int | Raw paired reads from AMR target-enriched sequencing, before any filtering. | 3.11 M to 25.46 M (mean 16.2 M) | Confirmed |
| 9 | `AMR_QC_paired_reads` | int | Paired reads remaining after quality trimming/filtering. Always <= raw. | 3.05 M to 24.67 M | Confirmed |
| 10 | `AMR_filter_removed` | int | Reads removed by filtering. **Definition differs by sample type:** for Individual rows it equals raw minus non-host (quality filtering **plus** host removal); for Pen rows it equals raw minus QC (quality filtering **only**). Verified on every row. Do not compare across sample types. | 0.21 M to 8.48 M | Confirmed (inconsistency) |
| 11 | `AMR_filter_proportion` | float | `AMR_filter_removed / AMR_raw_paired_reads` (pen values rounded to 4 decimals). Inherits the definition problem above. | 0.015 to 0.386; mean 0.229 (individual), 0.036 (pen) | Confirmed |
| 12 | `AMR_nonhost_paired_reads` | int | Paired reads left after quality filtering and removal of reads aligning to the bovine genome. Always <= QC. | 2.12 M to 20.86 M | Confirmed |
| 13 | `Pair_label` | string | `Sample_type` + `_` + `Pair_ID`. | Individual_5, Pen_26 | Confirmed |
| 14 | `Pair_ID` | int | Intended key linking samples from the same animal or pen across time points. See pairing notes below. | 1 to 60 | Confirmed (with caveats) |
| 15 | `Parenteral_ADD` | float | Cumulative ADD from injected drugs before sampling. Equals the sum of the six `parenteral_*_ADD` columns (verified on all rows). | Ind. 2nd: 0 to 7. Pen: 0 to 1,457 | Confirmed |
| 16 | `Feed_ADD` | float | Cumulative ADD from in-feed drugs before sampling. **Pen values look far too large; see data-quality note 2.** | Ind. 2nd: 0 to 19. Pen: up to 2.17 M | Open (pen scale) |
| 17 | `Total_ADD` | float | `Parenteral_ADD + Feed_ADD` (verified on all rows). All individual 1st-time-point samples are 0 (no exposure yet). | Ind. 2nd: 0 to 25. Pen: up to 2.17 M | Confirmed |
| 18 | `DOF` | int | Days on feed at the time of sampling. | 0 to 222 (see below) | Confirmed |
| 19 | `DOF_cat` | int | DOF category code, 1 to 5. Observed ranges: 1 = 0-3, 2 = 5-70, 3 = 74-120, 4 = 125-177, 5 = 200-222. Matches the paper's five bins (arrival-3, 4-70, 71-120, 121-180, >180). | 1 (66), 2 (41), 3 (49), 4 (33), 5 (3) | Confirmed |
| 20 | `Feedlot` | int | Anonymised feedlot code. Treat as categorical, not numeric. | 5 (36), 21 (76), 31 (42), 42 (38) | Confirmed |
| 21 | `Feedlot_categories` | string | `"Feedlot_" + Feedlot`. Same information as column 20 as text. | Feedlot_5, _21, _31, _42 | Confirmed |
| 22 | `PEN.ID_num` | float | Pen identifier. **Filled only for Individual samples** (94 rows); blank for all 98 Pen rows. Appears to be feedlot code followed by a 4-digit pen number (420118 = feedlot 42, pen 0118; 50176 = feedlot 5, pen 0176). Both samples from one animal share a pen. 27 distinct pens. | e.g. 420118, 50176 | Inferred |
| 23 | `total_tetracycline_ADD` | float | Cumulative tetracycline ADD (feed + injected). Equals feed + parenteral for individuals; **not** for pens (see note 2). | Ind.: 0 to 18.7. Pen: up to 2,096 | Open (pen scale) |
| 24 | `total_MLS_ADD` | float | Cumulative macrolide-lincosamide-streptogramin ADD (equals `feed_MLS_ADD + parenteral_MLS_ADD` on all rows). | Ind.: 0 to 3.1. Pen: up to 1.03 M | Open (pen scale) |
| 25 | `feed_MLS_ADD` | float | In-feed MLS ADD. | Ind.: 0 to 0.1. Pen: up to 1.03 M | Open (pen scale) |
| 26 | `feed_tetracycline_ADD` | float | In-feed tetracycline ADD. | Ind.: 0 to 18.7. Pen: up to 2.17 M | Open (pen scale) |
| 27 | `parenteral_betalactams_ADD` | float | Injected beta-lactam ADD. | 0 to 46 | Confirmed |
| 28 | `parenteral_MLS_ADD` | float | Injected MLS (macrolide) ADD. **For pens, this column likely holds fluoroquinolone values; see note 1.** | Ind.: 0 to 3. Pen: 0 to 1,251 | Open (label) |
| 29 | `parenteral_phenicol_ADD` | float | Injected phenicol ADD. | 0 to 117 | Confirmed |
| 30 | `parenteral_fluoroquinolones_ADD` | float | Injected fluoroquinolone ADD. **For pens, this column likely holds MLS values; see note 1.** | 0 to 12 | Open (label) |
| 31 | `parenteral_sulfonamide_ADD` | float | Injected sulfonamide ADD. | 0 to 30 | Confirmed |
| 32 | `parenteral_tetracycline_ADD` | float | Injected tetracycline ADD. | Ind.: 0 to 4. Pen: 0 to 1,048 | Confirmed (means match paper Table 1) |
| 33 | `resistome_raw_mapped_reads` | int | De-duplicated reads aligning to MEGARes resistance genes (SNP-dependent genes excluded per the paper). Column sums of Table 4 are 94% to 100% of this value (mean 99%). About 4% of non-host reads (range 1% to 11%). | 49 K to 895 K (mean 492 K) | Confirmed (approx.) |
| 34 | `resistome_CSS_counts` | float | Per-sample total of cumulative-sum-scaled (CSS) normalised resistome counts. The paper normalises with CSS (metagenomeSeq). Exact calculation could not be reproduced from Table 4. | 5,669 to 31,657 | Inferred |
| 35 | `AMR_class_Richness` | int | Number of AMR drug classes detected in the sample. Runs about 1 higher than the count of classes with non-zero reads in Table 4 (IA13: 14 vs 13). | 10 to 17 | Open (criteria) |
| 36 | `AMR_class_Shannon` | float | Shannon diversity of the class-level resistome. Consistent with natural-log Shannon (r = 0.997 vs recomputation from Table 4 raw counts; mean abs. difference 0.03). | 0.56 to 2.04 | Confirmed (approx.) |
| 37 | `AMR_mech_Richness` | int | Number of resistance mechanisms detected. Runs about 2 higher than the Table 4 recount (IA13: 33 vs 31). | 19 to 54 | Open (criteria) |
| 38 | `AMR_mech_Shannon` | float | Shannon diversity of the mechanism-level resistome. | 0.91 to 2.78 | Confirmed (approx.) |

## DOF by group (verified)

| Group | DOF range |
|---|---|
| Individual - 1st | 1 (all) |
| Individual - 2nd | 69 to 171 |
| Pen - 1st | 0 to 68 |
| Pen - 2nd | 2 to 144 |
| Pen - 3rd | 94 to 222 |

Some pen 1st-time-point samples have DOF up to 68, even though the paper describes them as collected soon after occupancy.

## Pairing notes

- **Individuals:** 94 samples but 53 distinct `Pair_ID` values. Only **41 IDs have both time points**; 12 have one only. Complete pairs: 41 x 2 + 12 singletons = 94. The paper says both samples were required for eligibility, but DNA yield exclusions (120 selected, 94 used) appear to have broken some pairs.
- **Pens:** 44 distinct `Pair_ID` values. 33 have 1st + 2nd, 10 have 1st + 2nd + 3rd, and **1 has two 2nd-time-point samples and no 1st**. The paper says 44 samples per time point; this file has 43 (1st) and 45 (2nd).
- `Pair_ID` and `Pair_label` stay consistent within a pair; `Group_num` does not.
- Individual samples and pen samples cannot be linked by pen in this file, because `PEN.ID_num` is blank for pens.

## Data-quality issues to resolve before trusting these columns

1. **Likely swapped labels for pens: `parenteral_MLS_ADD` and `parenteral_fluoroquinolones_ADD`.** Pen 2nd time point means in the CSV are 210.8 (MLS) and 2.7 (fluoroquinolones). The paper's Table 1 gives 209.6 for fluoroquinolones and 2.7 for MLS, and its text says fluoroquinolone exposure was the large one in six pens. Pen 1st time point matches the same way (197.5 / 0.5). Individuals are unaffected (fluoroquinolone is 0 there). Which source has the mistake is unknown.
2. **Pen feed ADD scale does not match the paper.** Pen 2nd time point means in the CSV vs paper Table 1: `Feed_ADD` 695,435 vs 1,745.5; `feed_tetracycline_ADD` 664,051 vs 1,739.8; `feed_MLS_ADD` 31,384 vs 5.7. In the CSV, `feed_tetracycline_ADD` exceeds `total_tetracycline_ADD` (664 K vs 282), which is impossible if total = feed + parenteral. Individual rows are internally consistent and match Table 1. The paper's low/medium/high pen categories (<400, 400-1,100, >1,100 ADD) cannot be reproduced from the CSV values.
3. **`AMR_filter_removed` / `AMR_filter_proportion` mean different things for individuals vs pens** (see column 10). The paper's 22.9% (individual) matches this file; its 18.7% (pen) does not (file gives 3.6%), because pen host-removal is not counted here.
4. **Richness values** are 1 to 2 higher than a recount from Table 4. Likely a different input matrix (for example, including SNP-dependent genes), but not confirmed.

## Open questions for the data owners

- What is `Group_num` supposed to represent?
- Which `parenteral_MLS_ADD` / `parenteral_fluoroquinolones_ADD` labelling is correct for pens?
- What are the units/scaling of pen-level feed ADD columns?
- How were richness and `resistome_CSS_counts` calculated, and from which matrix?
- Which `Pair_ID` has two 2nd-time-point pen samples, and which is the true partner?
