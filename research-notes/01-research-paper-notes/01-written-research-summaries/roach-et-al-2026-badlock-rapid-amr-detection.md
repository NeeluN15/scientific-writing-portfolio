# BADLOCK: A Rapid, Inexpensive Diagnostic for Bacterial Pathogen and Antimicrobial Resistance Detection

![Visual summary of BADLOCK and CRISPR-Cas13a-based bacterial and AMR detection](../02-visual-research-summaries/badlock-rapid-bacterial-amr-detection-visual-summary.png)

## 1. Paper Information

**Title:** A rapid, inexpensive diagnostic for bacterial pathogen and resistance detection in resource-limited settings

**Authors:** David J. Roach, Bhrus Pun Sangruji, Shriya Bhat, Selama Tesfamariam, Ishay Ben-Zion, Miriam Bern, Josephine Bagnall, Noam Shoresh, Lisa Milien, and Roby P. Bhattacharyya.

**Journal:** *Science Advances*

**Publication date:** 2 October 2026

**Volume and issue:** Volume 12, Issue 40

**Article number:** eaeb6630

**DOI:** https://doi.org/10.1126/sciadv.aeb6630

**Research area:** Antimicrobial resistance, molecular diagnostics, CRISPR-based detection, infectious diseases, and point-of-care diagnostics.

---

## 2. Background and Research Problem

Antimicrobial resistance (AMR) is a major global health challenge. Its impact is particularly severe in regions where clinical laboratories have limited access to advanced diagnostic instruments, trained personnel, and reliable testing infrastructure.

Bloodstream infections (BSIs) are especially concerning because delayed identification of the causative pathogen can delay appropriate antimicrobial treatment. Conventional laboratory workflows generally involve blood culture, bacterial isolation, species identification, and antimicrobial susceptibility testing.

Depending on the laboratory infrastructure and bacterial growth characteristics, this process can take approximately 2–7 days. During this period, clinicians may have to make treatment decisions without complete information about the infecting organism or its resistance profile.

Existing molecular diagnostic platforms can provide faster results, but many depend on expensive instruments, specialized facilities, or complex workflows.

The researchers therefore sought to develop a diagnostic approach that could simultaneously identify bacterial pathogens and important antimicrobial resistance genes while requiring relatively simple equipment.

## 3. Research Objective

The study aimed to develop and evaluate **BADLOCK (Bacterial and AMR Detection by SHERLOCK)**, a molecular diagnostic platform combining recombinase polymerase amplification (RPA) with CRISPR-Cas13a detection.

The central objectives were to:

- Detect clinically relevant Gram-negative bacterial pathogens.
- Identify selected antimicrobial resistance genes.
- Evaluate the platform using clinical positive blood culture specimens.
- Assess whether the method could operate with relatively basic laboratory equipment.
- Explore its potential application in urinary tract infection (UTI) testing.

The broader goal was to make rapid pathogen and resistance detection more accessible in resource-limited healthcare settings.

## 4. Understanding the BADLOCK Technology

BADLOCK builds on the SHERLOCK molecular detection platform, which uses CRISPR-Cas13a to recognize specific RNA sequences.

The assay combines two major processes:

**A. Target amplification using RPA**

Recombinase polymerase amplification is an isothermal amplification technique. Unlike conventional PCR, it does not require repeated temperature cycles.

In BADLOCK, target DNA is amplified using RPA primers. A T7 promoter sequence incorporated into the amplification product enables subsequent transcription into RNA.

**B. Target recognition using CRISPR-Cas13a**

The amplified target is transcribed into RNA. A CRISPR-Cas13a complex containing a target-specific guide RNA recognizes the corresponding RNA sequence.

When Cas13a binds its matching target, it becomes activated and exhibits collateral RNase activity. This activity cleaves nearby reporter RNA molecules.

The reporter molecules carry a fluorophore and a quencher. When the reporter remains intact, the quencher suppresses fluorescence. Cleavage separates the fluorophore from the quencher, allowing a fluorescent signal to be detected.

The resulting fluorescence indicates the presence of the specific target sequence.

**Simplified detection sequence:**

1. Target DNA is amplified using RPA.
2. The amplified DNA is transcribed into RNA through T7 transcription.
3. CRISPR-Cas13a recognizes the target RNA.
4. Activated Cas13a cleaves fluorescent reporter RNA.
5. Fluorescence is measured to determine whether the target is detected.

A key advantage is that the amplification and CRISPR detection steps are integrated into a simplified reaction workflow.

## 5. Target Selection

The researchers designed a panel covering nine Gram-negative bacterial targets and four antimicrobial resistance genes.

### Bacterial targets

The bacterial panel included:

- *Escherichia coli*
- *Klebsiella pneumoniae*
- *Enterobacter cloacae* complex
- *Citrobacter freundii*
- *Serratia marcescens*
- *Proteus mirabilis*
- *Stenotrophomonas maltophilia*
- *Pseudomonas aeruginosa*
- *Acinetobacter baumannii*

The selection was based on the clinical relevance of these organisms, including their contribution to Gram-negative bloodstream infections and their implications for antimicrobial treatment.

### Antimicrobial resistance gene targets

The resistance panel included:

| Resistance gene | Broad significance |
|---|---|
| **blaCTX-M-15** | Extended-spectrum beta-lactamase associated with resistance to extended-spectrum cephalosporins |
| **blaKPC** | Carbapenemase gene |
| **blaNDM** | Metallo-beta-lactamase gene |
| **blaOXA-48** | Carbapenemase gene |

These targets represent important mechanisms associated with resistance to broad-spectrum beta-lactam antibiotics.

The assay uses separate target-specific primer and CRISPR guide combinations. This allows multiple bacterial and resistance targets to be investigated using a common platform.

## 6. Experimental Design and Validation

The researchers evaluated BADLOCK using clinical positive blood culture specimens and additional samples with known resistance gene content.

### Blood culture validation

The study included:

- 194 sequentially collected clinical blood culture specimens growing Gram-negative rods.
- 69 mock samples generated using banked isolates enriched for the targeted resistance genes.
- 2,224 individual reactions across the evaluated cohorts.

The researchers compared BADLOCK results with established laboratory methods used to identify bacterial species and resistance genes.

Species identification was assessed against conventional clinical microbiology results, including MALDI-TOF-based identification. Resistance gene detection was evaluated using molecular reference methods and characterized isolates.

### Urinary tract infection proof-of-concept

The researchers also explored the potential application of BADLOCK to urine specimens for UTI detection.

This was a separate proof-of-concept evaluation using mock urine samples prepared from banked isolates. It should not be confused with the primary clinical bloodstream infection validation.

## 7. Major Findings

### A. Blood culture performance

Across the evaluated blood culture and supplemental sample cohorts, the researchers conducted 2,224 individual reactions.

The reported reaction-level accuracy was:

**97.6% (2,171/2,224)**

At the assay level:

- 306 assays were evaluated.
- 274 assays (89.5%) showed perfect or partial concordance with the reference results.
- 255 assays showed perfect concordance.
- 19 assays showed partial concordance, meaning at least one pathogen was correctly detected.

These findings demonstrate promising analytical performance across the evaluated target panel.

### B. UTI proof-of-concept results

In the separate UTI evaluation, BADLOCK achieved:

- 98.0% reaction-level accuracy.
- 95.3% assay-level perfect or partial concordance (41/43 assays).

These results suggest that the platform may have applications beyond bloodstream infection testing, although further clinical validation is required.

### C. Equipment requirements

The published study describes a workflow requiring a heat block and a basic fluorometer for fluorescence-based detection.

This is relevant because it reduces dependence on sophisticated molecular diagnostic instruments.

## 8. Why This Research Matters

The importance of BADLOCK lies in its attempt to combine pathogen identification and resistance gene detection within one simplified molecular diagnostic platform.

Its potential contributions include:

**Earlier diagnostic information:** Detecting bacterial targets and selected resistance genes together could help clinicians obtain useful information sooner than with conventional workflows.

**AMR-focused diagnostics:** Identifying important resistance genes may provide additional information when selecting appropriate antimicrobial treatment.

**Simplified instrumentation:** The use of a heat block and basic fluorometer could make the technology more accessible to laboratories with limited infrastructure.

**Potential scalability:** A target-specific assay design could potentially be adapted to additional pathogens or resistance markers.

**Broader diagnostic applications:** The exploratory urine testing suggests that the approach may be investigated for other infection types.

## 9. Limitations and Critical Evaluation

Despite its promising results, several limitations should be considered.

### 1. Restricted target panel

BADLOCK detects nine selected Gram-negative bacterial targets and four resistance genes. It cannot identify every bacterial pathogen or resistance mechanism.

A negative result therefore does not rule out bacterial infection or antimicrobial resistance.

### 2. Positive blood culture requirement

The primary bloodstream infection evaluation used positive blood culture specimens. The study does not establish that the same performance can be achieved by testing untreated patient blood directly.

This distinction is important when interpreting claims about direct-from-patient diagnostics.

### 3. Gene detection is not equivalent to phenotypic susceptibility testing

Detecting a resistance gene does not provide a complete antimicrobial susceptibility profile.

Resistance can involve additional genes, mutations, regulatory changes, and other mechanisms. A gene-positive result also does not automatically establish the full clinical susceptibility pattern of an isolate.

### 4. Interpretation of accuracy metrics

The reported 97.6% accuracy is calculated at the individual reaction level, not at the patient or specimen level.

Similarly, the 89.5% figure represents assays with perfect or partial concordance. It should not be interpreted as sensitivity, specificity, or overall patient-level diagnostic accuracy.

### 5. Further clinical validation

The platform requires additional evaluation across larger and more diverse patient populations, healthcare settings, and pathogen distributions.

The separate UTI assessment is a proof-of-concept evaluation rather than definitive evidence of routine clinical performance.

### 6. Implementation considerations

Before routine clinical adoption, the platform would need further assessment of operational reproducibility, diagnostic performance across settings, quality control, workflow integration, and cost-effectiveness.

## 10. Overall Interpretation

BADLOCK represents an interesting application of CRISPR-Cas13a technology to infectious disease diagnostics.

By combining isothermal amplification with sequence-specific CRISPR recognition, the researchers developed a simplified platform capable of detecting selected Gram-negative bacterial pathogens and clinically important resistance genes.

The validation results are encouraging, particularly given the limited equipment requirements. However, the findings should be interpreted within the scope of the evaluated samples and target panel.

The study does not demonstrate that BADLOCK can replace conventional antimicrobial susceptibility testing or detect all possible causes of bloodstream infection. Instead, it presents a promising diagnostic approach that could complement existing microbiology workflows after further validation.

**The central contribution of this research is the integration of bacterial pathogen detection and selected AMR gene detection into a simplified CRISPR-based diagnostic workflow designed with resource-limited settings in mind.**

## 11. Key Scientific Concepts to Understand

| Concept | Relevance to the paper |
|---|---|
| Antimicrobial resistance | The clinical problem motivating the diagnostic platform |
| Bloodstream infections | The primary clinical application evaluated |
| Isothermal amplification | Enables DNA amplification without conventional PCR cycling |
| Recombinase polymerase amplification | Amplifies target DNA |
| T7 transcription | Converts amplified DNA into RNA for Cas13a recognition |
| CRISPR-Cas13a | Provides sequence-specific RNA recognition and collateral cleavage |
| Fluorescent reporter | Produces a measurable signal following reporter cleavage |
| Resistance genes | Molecular markers used to identify selected resistance mechanisms |
| MALDI-TOF | Reference method used for bacterial species identification |
| Reaction-level accuracy | Measures the correctness of individual target reactions |

## 12. Personal Research Takeaway

This paper illustrates how molecular biology, CRISPR technology, and diagnostic engineering can be combined to address a clinically important problem.

One particularly interesting aspect is the transition from identifying a pathogen alone to simultaneously investigating the genetic basis of selected antimicrobial resistance mechanisms.

For AMR research, this highlights the importance of developing diagnostic methods that provide both organism-level and resistance-associated information.

The study also demonstrates the potential of adapting sophisticated molecular technologies into simpler workflows that may be more practical in settings with limited laboratory infrastructure.

**Research question inspired by this paper:**

How could CRISPR-based diagnostic platforms be expanded to detect a broader range of antimicrobial resistance determinants while maintaining affordability, analytical reliability, and ease of use in resource-limited clinical laboratories?

---

## References

1. Roach, D. J., Sangruji, B. P., Bhat, S., et al. (2026). A rapid, inexpensive diagnostic for bacterial pathogen and resistance detection in resource-limited settings. *Science Advances, 12*(40), eaeb6630. https://doi.org/10.1126/sciadv.aeb6630

2. Published article: https://pmc.ncbi.nlm.nih.gov/articles/PMC13632719/

3. PubMed record: https://pubmed.ncbi.nlm.nih.gov/42826192/

**Note:** This research summary is an independent educational interpretation of the published study. It is not a reproduction of the original article.
