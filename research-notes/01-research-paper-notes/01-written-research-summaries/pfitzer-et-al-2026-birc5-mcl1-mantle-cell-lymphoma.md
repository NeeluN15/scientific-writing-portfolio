# Inhibition of BIRC5 and MCL-1 to Overcome Drug Resistance in Mantle Cell Lymphoma

![Visual summary of BIRC5 and MCL-1 inhibition in mantle cell lymphoma](../02-visual-research-summaries/birc5-mcl1-mantle-cell-lymphoma-visual-summary.png)

## 1. Publication Details

- **Title:** Inhibition of BIRC5 and MCL-1 as a potential treatment strategy to overcome drug resistance in Mantle Cell Lymphoma
- **Authors:** Jeremiah Pfitzer, Sayak Chakravarti, Suman Mazumder, Fengzhi Li, Ujjal Kumar Mukherjee and Amit Kumar Mitra
- **Journal:** *Blood Cancer Journal*
- **Publication date:** 11 March 2026
- **Volume:** 16
- **Article number:** 28
- **DOI:** https://doi.org/10.1038/s41408-026-01467-1
- **Article type:** Correspondence / Letter
- **Access:** Open access

## 2. Background and Research Problem

Mantle cell lymphoma (MCL) is an aggressive and biologically heterogeneous form of non-Hodgkin lymphoma that develops from malignant B lymphocytes. Although patients may initially respond to chemotherapy and targeted treatments, including Bruton tyrosine kinase inhibitors (BTKis) and proteasome inhibitors (PIs), resistance can develop.

Relapsed or refractory MCL remains a significant therapeutic challenge. The survival mechanisms that allow malignant cells to avoid apoptosis and continue proliferating contribute to treatment failure.

This study investigates two proteins associated with cancer-cell survival and treatment resistance:

- **BIRC5 (Survivin):** A member of the inhibitor of apoptosis protein family. It supports cell survival by interfering with apoptotic processes and is associated with cancer progression and treatment resistance.
- **MCL-1:** A pro-survival member of the BCL-2 protein family. It helps regulate mitochondrial integrity and the intrinsic apoptotic pathway, allowing cancer cells to resist cell death.

The researchers investigated whether inhibiting these proteins could make resistant MCL cells more susceptible to treatment.

## 3. Research Objective

The primary objective was to evaluate whether inhibition of BIRC5 and MCL-1 could:

1. Reduce the viability of MCL cells, including drug-resistant cell populations.
2. Enhance the effects of existing treatments such as ibrutinib and bortezomib.
3. Promote apoptosis through mitochondrial-mediated mechanisms.
4. Target cell populations associated with treatment resistance and cancer stem-like characteristics.
5. Identify molecular pathways and gene-expression changes associated with treatment response.

## 4. Scientific Rationale

The researchers used two small-molecule inhibitors:

| Target | Inhibitor | Biological role |
|---|---|---|
| BIRC5 / Survivin | YM155 | Inhibits a protein associated with suppression of apoptosis |
| MCL-1 | S63845 | Inhibits a mitochondrial pro-survival protein |

The hypothesis was that simultaneously interfering with different cancer-cell survival mechanisms could produce stronger anticancer effects than targeting either mechanism alone.

The study also examined combinations of these inhibitors with two established treatment classes:

- **Ibrutinib:** A Bruton tyrosine kinase inhibitor (BTKi).
- **Bortezomib:** A proteasome inhibitor (PI).

## 5. Methodology

### A. Pharmacogenomics-based target selection

The research builds on the authors' secDrug computational pipeline, which uses pharmacogenomics data and a modified greedy algorithm involving minimal set-cover optimisation and regularisation to identify potential secondary drug candidates for resistant cancers.

BIRC5 and MCL-1 were identified as promising targets for drug-resistant B-cell malignancies.

### B. In-vitro cytotoxicity assays

The researchers evaluated YM155 and S63845 individually in four MCL cell lines:

- JEKO1 and MINO-P: Representing treatment-sensitive models.
- Z-138: Representing innate resistance.
- MINO-VR: Representing clonally derived acquired resistance.

Cell viability was assessed following treatment with the individual inhibitors and their combinations with ibrutinib or bortezomib.

### C. Drug synergy analysis

The combination effects were evaluated using the Chou–Talalay method.

Two important parameters were considered:

- **Combination Index (CI):** Used to assess whether combined treatments produce synergistic effects.
- **Dose Reduction Index (DRI):** Estimates how much the dose of an individual drug can be reduced when used in combination to achieve a comparable effect.

The authors considered CI values below 0.9 indicative of synergy.

### D. Apoptosis and mitochondrial analysis

The study used:

- Annexin-V staining followed by flow cytometry to assess apoptosis.
- Caspase 3/7 activity assays to evaluate activation of apoptotic pathways.
- JC-1 staining to assess mitochondrial membrane potential.

A shift in JC-1 fluorescence from red towards green indicated mitochondrial depolarisation, supporting the involvement of mitochondrial dysfunction in treatment-induced apoptosis.

### E. Cancer stem-like characteristics

Aldehyde dehydrogenase (ALDH) activity was examined because elevated ALDH activity is associated with cancer stem-like properties and treatment resistance in several cancers.

The researchers compared ALDH activity between sensitive and resistant MCL models and assessed its response to YM155.

### F. Transcriptomic analysis

The researchers integrated single-cell and bulk RNA sequencing:

- Single-cell RNA sequencing (scRNA-seq) examined baseline expression of BIRC5 and MCL-1 across cell populations.
- Bulk RNA sequencing identified gene-expression changes following treatment.
- Ingenuity Pathway Analysis (IPA) was used to interpret altered pathways and predicted upstream regulators.

### G. Patient-dataset validation

The treatment-associated gene-expression signatures were examined using publicly available patient datasets, including:

- GSE141335: Primary MCL patient samples.
- TCGA diffuse large B-cell lymphoma (DLBC) dataset: Used for additional analysis of associations between differentially expressed genes and clinical outcomes.

## 6. Major Findings

### A. Both inhibitors reduced MCL cell viability

YM155 and S63845 demonstrated cytotoxic activity across the tested MCL cell lines, including models representing innate and acquired resistance.

Reported single-agent IC50 ranges were:

- **YM155:** 1.57–5.64 nM.
- **S63845:** 250 nM–4.7 µM.

These findings support the potential of targeting BIRC5 and MCL-1 across different MCL treatment-response backgrounds.

### B. Combination treatment enhanced cytotoxicity

Combining YM155 or S63845 with ibrutinib or bortezomib produced stronger cytotoxic effects than treatment with the established drugs alone.

The authors reported combination index values consistently below 0.7 in these combination experiments, indicating synergistic effects under their analysis criteria.

The reported median dose reduction indices for ibrutinib were:

- YM155 + ibrutinib: 26.28.
- S63845 + ibrutinib: 62.60.

For bortezomib, the reported median values were:

- YM155 + bortezomib: 7.95.
- S63845 + bortezomib: 52.52.

These findings suggest that adding the experimental inhibitors could substantially reduce the effective doses of the existing treatments in the tested cell models.

### C. Dual inhibition of BIRC5 and MCL-1 showed synergy

The combination of YM155 and S63845 produced substantial synergistic cell-killing activity.

The reported combination index at IC50 was 0.550.

The corresponding dose reduction indices were:

- YM155: 2.454.
- S63845: 7.032.

This supports the study's central hypothesis that simultaneously inhibiting two different survival pathways may be an effective strategy against resistant MCL cells.

### D. Treatment induced mitochondrial-mediated apoptosis

Annexin-V staining and caspase 3/7 assays supported apoptosis following treatment.

JC-1 staining also showed a shift from red to green fluorescence, indicating a loss of mitochondrial membrane potential.

Together, these observations support the involvement of mitochondrial dysfunction and apoptosis in the cytotoxic effects of YM155 and S63845.

### E. YM155 reduced ALDH activity in resistant cells

The researchers observed more than ten-fold higher ALDH activity in drug-resistant MCL cell lines compared with drug-sensitive models.

YM155 treatment produced a greater than 90% reduction in ALDH activity in resistant MCL cells compared with untreated controls.

This finding is particularly interesting because ALDH activity is associated with cancer stem-like characteristics and treatment resistance.

### F. Single-cell sequencing supported the relevance of both targets

Baseline single-cell RNA sequencing was performed using the MINO-P/MINO-VR cell-line pair.

The analysis included:

- 3,841 cells.
- 89,856,511 paired-end reads.

The researchers observed high baseline expression of BIRC5 and MCL-1 across the majority of the analysed single-cell subpopulations, supporting the rationale for targeting these proteins.

### G. Transcriptomic analysis identified treatment-associated changes

Bulk RNA sequencing revealed substantial changes in gene expression following treatment.

For YM155:

- 1,221 genes were significantly differentially expressed.
- 857 genes had an absolute fold change of at least 1.5.
- 59 differentially expressed genes were shared across the analysed MCL cell lines at the specified fold-change threshold.

For S63845:

- 367 genes were significantly differentially expressed.
- 132 genes had an absolute fold change of at least 1.5.
- 70 differentially expressed genes were shared across the analysed cell lines.

Five genes were common to the single-agent treatment signatures of YM155 and S63845:

- ABCG1
- EPHX1
- SQSTM1
- GADD45G
- NQO1

The pathway analysis associated YM155 treatment with pro-apoptotic changes and alterations in pathways involving mTOR signalling, mitosis, cell-cycle checkpoints and chromosomal stability.

S63845 treatment was associated with mitochondrial dysfunction, oxidative phosphorylation and changes involving autophagy and proteasomal degradation.

### H. Patient-dataset analysis provided additional support

The authors compared treatment-associated gene-expression changes with publicly available patient datasets.

Several genes and pathways affected by treatment were associated with biological processes such as apoptosis, cell proliferation, differentiation, oxidative phosphorylation, drug resistance and tumour progression.

Additional analysis using the TCGA DLBC dataset identified associations between several differentially expressed genes and clinical outcomes.

These analyses provide supporting biological evidence, but they do not demonstrate that YM155 or S63845 improves clinical outcomes in patients with MCL.

## 7. Scientific Significance

The study highlights BIRC5 and MCL-1 as potential therapeutic targets in drug-resistant mantle cell lymphoma.

Its most important contribution is the investigation of a dual-inhibition strategy that targets two distinct mechanisms supporting cancer-cell survival.

The combination of pharmacogenomics-based target selection, drug-response assays, apoptosis analysis and transcriptomic profiling provides a framework for identifying and evaluating candidate drug combinations.

The findings are particularly relevant to relapsed or refractory disease, where resistance to existing treatments remains a major challenge.

## 8. Limitations and Critical Evaluation

Although the results are promising, several limitations should be considered.

1. **Preclinical evidence:** The main experimental findings are based on in-vitro cell-line models. They do not establish efficacy or safety in patients.

2. **Limited model representation:** Four MCL cell lines cannot fully represent the biological and clinical heterogeneity of mantle cell lymphoma.

3. **Need for in-vivo validation:** The reported study does not establish therapeutic efficacy in animal models or humans.

4. **Clinical translation:** YM155 and S63845 require further evaluation regarding pharmacokinetics, toxicity, tolerability and clinically achievable drug exposure in this disease context.

5. **Interpretation of patient datasets:** Associations between gene-expression signatures and clinical outcomes are supportive but cannot independently establish treatment benefit or causality.

6. **Mechanistic complexity:** Although apoptosis, mitochondrial changes and transcriptomic alterations were investigated, further experiments are needed to establish the precise molecular mechanisms responsible for the observed drug synergy.

These limitations are important when interpreting the findings as a potential therapeutic strategy rather than an established treatment.

## 9. Future Research Directions

Potential follow-up investigations include:

- Validation in patient-derived MCL samples and additional resistant models.
- In-vivo evaluation of YM155 and S63845, individually and in combination.
- Investigation of toxicity and therapeutic windows.
- Further mechanistic studies of BIRC5–MCL-1 pathway interactions.
- Identification of biomarkers that predict response to dual inhibition.
- Evaluation of combination strategies alongside established MCL treatments.

## 10. Conclusion

This study provides preclinical evidence that inhibition of BIRC5 using YM155 and MCL-1 using S63845 can reduce MCL cell viability and enhance the effects of existing treatments in drug-sensitive and drug-resistant cell models.

The combination of YM155 and S63845 demonstrated synergistic cytotoxic activity, while apoptosis assays and transcriptomic analyses provided additional insight into the biological effects of treatment.

The findings identify dual inhibition of BIRC5 and MCL-1 as a promising research direction for overcoming treatment resistance in mantle cell lymphoma. Further in-vivo and clinical studies are necessary before this strategy can be considered a treatment option.

## 11. Key Scientific Concepts

| Term | Explanation |
|---|---|
| Mantle cell lymphoma | An aggressive B-cell non-Hodgkin lymphoma |
| BIRC5 / Survivin | A protein associated with inhibition of apoptosis and cancer-cell survival |
| MCL-1 | A pro-survival BCL-2 family protein involved in mitochondrial apoptosis regulation |
| YM155 | Small-molecule inhibitor used to target Survivin/BIRC5 |
| S63845 | Small-molecule MCL-1 inhibitor |
| BTKi | Bruton tyrosine kinase inhibitor |
| Proteasome inhibitor | A drug that blocks protein degradation through the proteasome |
| ALDH | Aldehyde dehydrogenase; activity can be associated with cancer stem-like populations |
| IC50 | Concentration required to produce 50% inhibition of a measured response |
| Combination Index | A measure used to evaluate drug-combination interactions |
| Dose Reduction Index | An estimate of dose reduction achievable through combination treatment |
| scRNA-seq | Sequencing method that measures gene expression at single-cell resolution |
| Mitochondrial depolarisation | Loss of mitochondrial membrane potential, often associated with apoptosis |

## 12. Reference

Pfitzer, J., Chakravarti, S., Mazumder, S., Li, F., Mukherjee, U. K., & Mitra, A. K. (2026). Inhibition of BIRC5 and MCL-1 as a potential treatment strategy to overcome drug resistance in Mantle Cell Lymphoma. *Blood Cancer Journal, 16*, Article 28.

https://doi.org/10.1038/s41408-026-01467-1

**Research note:** This summary is based on the published article. The work presents preclinical findings and computational patient-dataset analyses; it should not be interpreted as evidence of established clinical efficacy.
