# The Wobble-Position Design Gap

### What Alltrna, Tevard and Shape Therapeutics built in 2026, what hC Bioscience proved by dying, and the one capability none of them claim

**ERI Labs** · Emergent Reality Intelligence · Jersey City, New Jersey · December 13, 2026

> Companions: *True Wobble-Aware Therapy for Ebola* · *Ebola Is a Compute Problem* · *Ebola Is a Business*

---

## In brief

2026 is the year tRNA therapeutics stopped being a proposal and became a clinical fact. On March 31, Alltrna received approval to dose the first engineered tRNA in humans. On December 8, it reported that molecule, AP003, was well tolerated across all five cohorts of its first-in-human trial. Nine days earlier, Tevard Biosciences published peer-reviewed evidence in *Science Advances* that suppressor tRNAs restore full-length dystrophin in Duchenne muscular dystrophy models. Shape Therapeutics advanced AI-designed RNA medicines toward the clinic on the strength of machine-designed guide RNAs and machine-designed delivery capsids.

Every one of these achievements is empirical. Each company reaches its results by building many candidate molecules, testing them, and learning from what survives. None of them claims to predict, before synthesis, what a candidate's wobble position will do inside a living cell, in a specific tissue, against a mutating target. That predictive capability — the design instrument this document names — remains unbuilt, and the 2026 landscape clarifies both why it is missing and who is closest to needing it.

---

## 1. Alltrna: the ML tRNA platform, now in humans

**Company.** Founded 2018 inside Flagship Labs; unveiled November 2021 as the first tRNA-therapeutic platform company. Launched with $50M of Flagship capital.

**What the platform does.** Alltrna's machine-learning engine has screened billions of tRNA molecules in silico across a combinatorial space the company sizes at roughly 10³⁴ possible engineered oligonucleotides, drawing on more than 120 natural and synthetic modifications available per nucleotide. The engine iteratively designs, tests, and learns, optimizing for structure, stability, selectivity, and readthrough efficiency. Reported design gains include roughly 100-fold activity improvements from sequence optimization, with further gains from machine-learned modification choices. The company has also built 3D homology models against published tRNA crystal structures to support structure-based design, and pioneered chemical synthesis of full-length modified tRNAs at preclinical scale — a manufacturing problem siRNA methods could not absorb, because tRNAs are longer and require coupling of modified nucleotides.

**Clinical record.** AP003, a chemically modified engineered tRNA in a clinically validated liver-directed lipid nanoparticle, entered a first-in-human Phase 1 in Australia in February–March 2026, targeting Arg-TGA premature termination codons in liver Stop Codon Disease. On December 8, 2026, Alltrna reported AP003 was generally well tolerated across all five cohorts, with no serious adverse events and a pharmacokinetic profile supporting further evaluation. A Phase 1 in phenylketonuria patients is planned for 2027, en route to a basket trial across liver inborn errors of metabolism.

**What it does not do.** The platform optimizes molecules empirically against assay endpoints. It does not publish predictive models of decoding behavior at the wobble position, does not model tissue-specific tRNA pools, and does not address pathogens. Its design loop is measured in years per program, appropriate for chronic rare disease and useless in an outbreak.

---

## 2. Tevard Biosciences: suppressor tRNAs at wild-type rescue levels

**What it does.** Tevard engineers suppressor tRNAs delivered as genes by AAV, so that the therapeutic tRNA is transcribed continuously inside the patient's cells rather than dosed as an oligonucleotide. Its third-generation candidates emerged from high-throughput screening of more than 80,000 variants.

**2026 record.** At ASGCT in May, Tevard presented roughly 100% restoration of full-length dystrophin in multiple mouse models of nonsense-mutation Duchenne muscular dystrophy, plus durable full-length titin rescue in mouse and human cardiomyocyte models of TTN-truncation cardiomyopathy. On September 9, that work was published in *Science Advances* (Oury et al.), describing highly potent UAA suppressor tRNAs evolved through an extensive screening campaign, with favorable tolerability. The company states its DMD and cardiomyopathy programs are being advanced toward the clinic.

**What it does not do.** Screening campaign: the phrase is the point. Potency was found, not predicted. The platform is gene-agnostic in theory but gene-by-gene in practice, chronic-disease-oriented, delivered by AAV to fixed tissues, and silent on viral targets, on mutation-resistance design, and on any predictive account of wobble geometry.

---

## 3. Shape Therapeutics: AI on both ends of the pipe

**What it does.** Shape applies machine learning at the two ends of the RNA-medicine problem that bracket the design gap: payload and delivery. Its RNAfix guide RNAs are AI-designed to recruit native ADAR enzymes and correct mutations at the RNA level; its capsid platform uses AI to engineer billions of viral capsid variants and select those that penetrate specific tissues, including a blood-brain-barrier-penetrant AAV5-derived capsid licensed to VectorY in a deal worth up to $1.2B in milestones. Its pipeline also includes tRNA programs.

**2026 record.** In August, Shape and the Rett Syndrome Research Trust announced a partnership funding non-human-primate studies of SHP-401, an AI-designed guide RNA correcting the MECP2 R168X mutation, intended to support IND-enabling studies. A 2026 bioRxiv paper reports lifespan extension in Rett syndrome mice via AI-guided ADAR editing.

**Why it matters to this argument.** Shape is the closest existence proof that AI-guided design can move an RNA medicine from sequence to IND-track in a few years — but its AI operates on guide-target complementarity and capsid tropism, both problems with enormous training datasets. No equivalent dataset exists for wobble-position decoding behavior in infected tissue, which is precisely why nobody has built the predictor.

---

## 4. hC Bioscience: the cautionary term in the set

hC Bioscience, founded 2021 with ARCH Venture Partners backing and a Takeda PIPE, pursued anticodon-engineered tRNAs delivered by LNP — a lead program in hemophilia A restoring Factor VIII, plus DMD and cancer programs. In March 2025, after reviewing preclinical animal data in the hemophilia program, the company shut down. The stated reasons: targeted delivery challenges and other factors. Roughly $72M could not carry a tRNA modality past the delivery wall.

The field's first death is as informative as its first success. A tRNA therapeutic is a molecule plus a delivery vehicle plus a tissue; failure at any term is fatal. Alltrna survived by borrowing a clinically validated liver LNP. Tevard survived by making delivery the patient's own cell, via AAV. The design instrument described below does not solve delivery, and nothing in this document claims it does. It attacks the term none of these companies could afford to leave to chance: which molecule to build in the first place.

---

## 5. The matrix

| | Alltrna | Tevard | Shape | hC (†2025) | **Named gap** |
|---|---|---|---|---|---|
| Modality | Synthetic modified tRNA, LNP | Suppressor tRNA gene, AAV | AI guide RNAs (ADAR), AI capsids; tRNA programs | Anticodon-engineered tRNA, LNP | Design instrument across all modalities |
| Design method | Empirical ML screening, 10³⁴ space | HT screening, 80,000+ variants | AI on sequence and delivery datasets | Platform screening | **Predictive wobble-position modeling** |
| Position 34 treatment | One variable among many, optimized by assay | Anticodon edited, then screened | Not the focus | Anticodon engineered | **The primary design surface** |
| Target class | Human genetic disease | Human genetic disease | Human genetic disease | Human genetic disease, cancer | **Pathogens, at outbreak speed** |
| Delivery | Solved for liver (validated LNP) | Solved by endogenous expression | AI-engineered capsids | **Unsolved — company died of it** | Out of scope |
| Clinical status | Phase 1 complete, positive, Dec 8, 2026 | Preclinical, clinic-bound, peer-reviewed | IND-track partnerships | Dead at preclinical | — |
| Prediction of decoding in living tissue | No | No | No | No | **The claim** |
| Mutation-resistance design | No | No | No | No | **The claim** |
| Loop speed suited to outbreaks | No (years) | No (years) | No (years) | No | **The claim** |

Read the last three rows as one sentence: the entire 2026 field, healthy and dead alike, designs by selection. Nobody designs by prediction. That is the gap, and 2026's own literature sharpens it.

---

## 6. The 2026 science that defines the gap precisely

Three results this year map the missing instrument from three directions:

- **The geometry, from first principles.** A May paper in *Nucleic Acids Research* (Liu et al.) used quantum mechanical calculations to compare how U34 and C34 modifications, including mnm⁵s²U and mcm⁵s²U, change state-transition energies and preorganize geometry-based recognition at the wobble position inside the ribosomal decoding center. The physics of the wobble pair is now computable in principle. It is not connected to any therapeutic design loop.
- **The modification writer, at atomic resolution.** A *Nature Communications* study resolved how Elp3 transports acetate through a conserved molecular tunnel between distant active sites to catalyze tRNA wobble-base modification. The enzyme family that writes the wobble's chemistry — the same ELP3 targeted by oncology wobble inhibitors — now has a mechanistic structure. It is not a design parameter in anyone's platform.
- **The measurement layer.** In November, University of Tokyo researchers combined nanopore sequencing with deep learning to identify tRNAs, quantify their abundance, and detect specific chemical modifications at single-molecule resolution, including sulfur modifications that conventional sequencing misses. For the first time, the dynamic modification state that makes wobble prediction hard is becoming measurable at scale. That measurement layer is exactly the training substrate a predictive model would require, and it is days-to-months old.

Put together: the physics is computable, the chemistry is structurally known, and the biology is becoming measurable. The instrument that would fuse the three — predicting position-34 behavior per codon, per tissue, per pathogen — does not exist. The companies above cannot build it with their current empirical loops, because their assays report outcomes, not the intermediate quantities a predictor needs.

---

## 7. What the landscape proves and what it refutes

**Proven by the landscape.**

1. The tRNA modality is real in humans — safety established December 8, 2026.
2. The wobble position is the load-bearing element: readthrough potency, stop suppression, and mutation-class targeting all run through the anticodon loop.
3. Delivery is the field's graveyard; hC Bioscience is its headstone. Any design claim that ignores delivery is incomplete, and this one concedes it.
4. Empirical loops win when the target is static, chronic, and tissue-simple. Liver stop-codon disease is all three. A monopartite RNA virus with a 19-kilobase genome, eight codon-defined species, and months-long outbreak clocks is none of them.

**Refuted by the landscape.**

1. "No compute is applied to tRNA design" — false. Alltrna's engine, Tevard's screen, and Shape's AI pipelines are compute, heavily so.
2. "The modality has no clinical future" — false as of this month.
3. "The market will not fund tRNA innovation" — false; Flagship, VectorY, and RSRT money all moved in 2025–2026.

**Surviving unchanged.** The narrow claim: *predictive, pathogen-directed, wobble-position-aware therapeutic design does not exist as of December 13, 2026, and no company in the competitive set is building it.* Each competitor's own framing confirms it: Alltrna sells empirically optimized molecules, Tevard screens eighty thousand variants to find what a predictor would have ranked first, Shape aims its AI where datasets are largest.

---

## 8. What would settle it

| Test | What it would show |
|---|---|
| Alltrna, Tevard, or Shape publishes a validated predictor of wobble-position decoding behavior, not an assay-trained optimizer | The gap has closed from inside the field |
| A designed therapeutic's position-34 choices reduce misincorporation or frameshifting versus a screening-derived baseline in cell culture | Prediction beats selection |
| A pathogen-directed tRNA or RNA therapeutic reaches a candidate in weeks, not years, on the strength of wobble-position modeling | The design loop has collapsed |
| The U34 quantum-calculation and nanopore-modification results are fused into one predictive, validated system | The three 2026 directions converge |

The claim fails if any row of that table is satisfied by the competitive set before any dedicated effort publishes. It is dated to December 13, 2026 so that failure has a timestamp.

---

## Sources

**Alltrna**
- [Alltrna tRNA Platform](https://www.alltrna.com/trna-platform)
- [Flagship Pioneering launches Alltrna, November 9, 2021](https://www.alltrna.com/press/flagship-pioneering-launches-alltrna-to-unlock-transfer-rna-biology-and-treat-thousands-of-diseases-with-a-single-trna-medicine)
- [ML-designed tRNAs, in vivo PTC readthrough, ASGCT 2024](https://www.alltrna.com/press/alltrna-applies-machine-learning-to-engineer-trna-oligonucleotides-with-significantly-improved-activity-and-demonstrates-in-vivo-readthrough-of-the-two-most-common-premature-termination-codons-in-genetic-disease)
- [First engineered tRNA synthesis at scale; 3D homology models](https://www.alltrna.com/press/alltrna-pioneers-new-processes-to-synthesize-chemically-modified-trnas)
- [AP003 first-in-human approval, March 31, 2026](https://www.prnewswire.com/news-releases/alltrna-announces-approval-to-initiate-first-in-human-clinical-trial-of-ap003-the-first-trna-therapeutic-to-enter-clinical-trials-302728901.html)
- [AP003 Phase 1 results, December 8, 2026](https://www.prnewswire.com/news-releases/alltrna-reports-phase-1-data-for-ap003-the-first-trna-therapeutic-in-clinical-development-302959470.html)
- [Fierce Biotech on the Phase 1 data, December 11, 2026](https://www.fiercebiotech.com/research/how-flagship-backed-alltrna-leveraging-trnas-treatment-genetic-disease)
- [Alltrna pipeline](https://www.alltrna.com/trna-medicines-pipeline)

**Tevard Biosciences**
- [ASGCT 2026: full dystrophin and titin rescue, May 14, 2026](https://tevard.reportablenews.com/pr/tevard-biosciences-presents-preclinical-data-showing-complete-dystrophin-restoration-and-robust-titin-rescue-with-suppressor-trna-therapy-at-asgct-2026)
- [Oury et al., *Science Advances*, September 9, 2026 (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13557089/)
- [Third-generation candidates from 80,000-variant screening](https://discover-pharma.com/tevard-biosciences-shows-full-length-protein-rescue-in-duchenne-muscular-dystrophy-and-dilated-cardiomyopathy-models/)

**Shape Therapeutics**
- [ShapeTX platform](https://shapetx.com/)
- [RSRT partnership for AI-designed RNA editing, August 6, 2026](https://pr.capitalpress.com/article/Shape-Therapeutics-and-Rett-Syndrome-Research-Trust-Announce-Partnership-to-Advance-a-One-Time-AI-Designed-RNA-Editing-Therapy-for-Rett-Syndrome/6a745bfe9ca6f9e041dc87bb)
- [Deal and pipeline analysis, AllSci, August 7, 2026](https://allsci.com/news/licensing-and-partnerships/rna-editing-rett-syndrome-shape-and-research/)

**hC Bioscience**
- [Fierce Biotech: tRNA biotech shutters after preclinical data, March 2025](https://www.fiercebiotech.com/biotech/arch-backed-hc-bioscience-closes-doors-after-seeing-early-data-trna-asset)
- [Company profile and status](https://biobase.whitefordresearch.com/companies/hc-bioscience)

**The 2026 science defining the gap**
- [Liu et al., quantum mechanical calculations of U34/C34 modifications in the ribosomal decoding center, *Nucleic Acids Research*, May 2026](https://academic.oup.com/nar/article/54/8/gkag299/8661662)
- [Elp3 acetate transport and wobble-base modification, *Nature Communications*, 2026](https://www.nature.com/articles/s41467-026-73699-5)
- [University of Tokyo: nanopore sequencing plus deep learning reads tRNA identity, abundance and modifications at single-molecule resolution, November 12, 2026](https://www.t.u-tokyo.ac.jp/en/press/pr2026-11-12-001)
