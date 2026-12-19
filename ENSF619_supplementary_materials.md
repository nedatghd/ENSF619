# Supplementary Materials — "Fair on the Benchmark, Fragile Beyond It: A Rapid Review of Debiased Vision-Language Models for Image-Text Retrieval"

Neda Taghinezhad and Ronnie de Souza Santos · ENSF 619, University of Calgary
Reporting standards: **PRISMA 2020** + **SEGRESS**. Protocol fixed 2026-12-13; search run 2026-12-13.

This single file summarizes the review's **protocol, search query, screening, PRISMA flow, data-extraction table, quality scores, certainty of evidence, and a PRISMA 2020 checklist**. It is a condensed companion to the paper; the full logs live in the replication package.

---

## 1. Protocol

**Main question.** How fair are debiased vision-language models (VLMs) in image-text retrieval?
**Definition.** A *debiased VLM* is an already-trained VLM to which a social-debiasing approach is applied (fine-tuning, an added module, or debiased weights); the review evaluates how the debiased model is assessed and how it performs.

**Research questions**
- **RQ1 — Evaluation setup:** datasets, fairness/utility metrics, sensitive attributes.
- **RQ2 — Approaches:** debiasing families and the life-cycle stage at which they act (training-time vs test-time; localized vs non-localized).
- **RQ3 — Effectiveness and cost:** fairness gain vs retrieval-utility loss, and cross-study consistency.
- **RQ4 — Test conditions:** clean, distribution shift, intersectional, imbalanced database, side effects, adversarial; plus stated limitations.
- **RQ5 — Gaps and future directions.**

**Evaluation-protocol categories (clarifies E2).**
- **A — Top-k retrieval fairness:** fairness of the top-k images for a neutral query (MaxSkew@k, NDKL, Bias@K, AbsBias@K, normalized entropy, MPR), including neutral-prompt skew on face datasets.
- **B — Threshold (range) retrieval fairness:** fairness of all images whose similarity to a neutral prompt passes a threshold (CABIN; DeAR reports A and B).
Results are synthesized **within** each category and never compared across them.

---

## 2. Eligibility criteria

**Inclusion**
- **I1** Proposes/evaluates a social-debiasing approach for a pretrained VLM **and** reports a quantitative image-text retrieval fairness result (≥ text-to-image) for the debiased model.
- **I2** ≥1 group-wise fairness result across ≥2 groups of a named sensitive attribute.
- **I4** English · **I5** Peer-reviewed, 2021–search date.
- **I6** Venue: CORE A*/A conference or Scimago Q1 journal. *Exception:* a below-cut-off paper found by snowballing with ≥50 OpenAlex citations is included (labelled "I6-exception").

**Exclusion**
- **E1** Non-social bias only · **E2** No retrieval fairness evaluation (classification/generation/captioning/VQA only) · **E3** Surveys/reviews · **E4** Preprints/workshops/grey literature/data deposits · **E5** Duplicates · **E6** Medical domain · **E7** Socio-economic/geographic bias only · **E8** Chat-style VLMs.

---

## 3. Search strategy

**Source:** OpenAlex (exact mode, required for wildcards), 2021–search date; exact OQL + reproduce URL saved.
**Manual venue check:** CVPR, ICCV, ECCV, WACV, NeurIPS, ICLR, ICML, ACL, EMNLP, NAACL, AAAI, FAccT, AIES, ACM MM, SIGIR.
**Snowballing:** one round, backward and forward.

**Boolean query**
```
( "vision-language" OR "vision and language" OR "language-image" OR "image-text"
  OR "text-image" OR "text-to-image" OR "image captioning" OR VLM OR VLMs OR CLIP
  OR OpenCLIP OR BLIP OR "multimodal model" OR "multimodal models"
  OR "cross-modal retrieval" OR "image retrieval" OR "image search" )
AND ( debias* OR mitigat* OR "bias removal" OR "bias reduction"
  OR "fair representation" OR "fairness-aware" OR neutraliz* )
AND ( gender OR race OR racial OR "skin tone" OR "skin tones" OR ethnic*
  OR demographic* OR "social bias" OR "social biases" OR "societal bias"
  OR "societal biases" OR "age bias" OR underrepresented OR inclusive
  OR stereotyp* OR "protected attribute" OR "protected attributes"
  OR "sensitive attribute" OR "sensitive attributes" )
```
**Result (2026-12-13):** 497 OpenAlex records; recall **13/13** on a quasi-gold standard. Manual database/venue searches returned 101 records, all duplicates of OpenAlex (0 new). Snowballing from the 20 then-included studies screened 181 unique records (from 1,042 references/citations after deduplication).

---

## 4. Screening and selection

- **Two phases:** metadata filter (remove non-peer-reviewed / out-of-scope) → title/abstract screening (exclude only clearly off-topic) → full-text check for a retrieval-fairness evaluation of the debiased model.
- **Logging:** every record logged with ID, Title, Year, Venue, Publisher, Source, Stage, Decision, Exclusion code, Reason.
- **Reliability:** an independently prompted AI agent blind-screened all 184 title/abstract records; agreement 176/184 = **95.7%**, Cohen's **κ = 0.85**; 8 disagreements were hard-to-judge records, first-author decision kept. (A separate 10% blind re-screen gave κ = 1.00 on 19 records; 0/50 audited exclusions overturned.)
- **Deduplication:** DOI first, then normalized title; published version kept over preprint.

**Deviations (reported in the paper):**
- Ghosh et al. (FAccT 2022) included by reviewer override for its adversarial evaluation (RQ4).
- CABIN kept under Category B (threshold retrieval).
- FairerCLIP first excluded under E2 in error; re-reading found a FairFace MaxSkew@1000 neutral-prompt experiment → included under Category A. All other full-text E2 exclusions re-checked.

---

## 5. PRISMA 2020 flow

**Identification (databases & registers)**
- Records identified: OpenAlex 497 + manual 101 = **598**.
- Removed before screening: duplicate records **101**; non-peer-reviewed / out-of-scope **313**.

**Screening (databases)**
- Records screened: **184** → excluded **151**.
- Reports sought for retrieval: **33** → not retrieved **1**.
- Reports assessed for eligibility: **32** → excluded **10** (E2 = 5, I1 = 3, I6 = 2).
- Included from database search: **22**.

**Other methods (snowballing)**
- Records assessed: **181** → excluded **175** → new studies **4** (+2 confirmed existing database records).

**Included total: 26 studies** (22 database + 4 snowballing; 2 via the I6 citation exception: Prompt Array [15], So-B-IT audit [12]).

---

## 6. Data-extraction schema

Per study: **Bibliographic** (ID, title, authors, year, venue, publisher, rank, first-author country, entry route) · **Model** (base VLM, pretraining data) · **Debiasing** (name, family, stage, localized?, needs attribute labels?) · **Evaluation** (protocol category A/B, retrieval direction, datasets, attributes, fairness metrics, utility metrics, baselines) · **Results** (fairness + utility before/after, direction of change) · **Test conditions** · **Stated limitations / future work** · **QA scores** · **Notes with page references**. Form piloted on 3 papers.

### Extraction table (26 included studies — condensed)

Legend — **Stage:** train = training-time; test = post-hoc on frozen VLM; rank = post-retrieval; pre = pre-training data. **Datasets:** FF FairFace, UTK UTKFace, F30K Flickr30K, Occ occupation sets, SCF SocialCounterfactuals. **Attr.:** G gender, R race, S skin tone, A age, P physical, I intersectional. **Conditions:** C clean, Sh shift, I intersectional, DB imbalanced database, SE side effects, Adv adversarial, U utility reported. **QA:** /8.

| # | Study | Family (stage) | VLM(s) | Datasets | Attr. | Conditions | QA |
|---|-------|----------------|--------|----------|-------|-----------|----|
| 16 | CLIP-clip | Projection (test) | CLIP+SCAN | COCO, F30K, Occ | G | C, U | 5.5 |
| 15 | Prompt Array | Prompt (train) | CLIP | FF, UTK | GR | C, Sh, SE, U | 6.5 |
| 30 | Subverting fair search | Evaluation (rank) | MMT | COCO | GS | Adv, U | 4.0 |
| 39 | DeAR | Adapter (train) | CLIP+FLAVA+BLIP+ALBEF | FF, PATA | GRA | C | 5.5 |
| 28 | PBM | Re-ranking (rank) | CLIP | Occ, COCO, F30K | GR | C, DB, U | 7.0 |
| 18 | BendVLM | Projection (test) | CLIP+FLAVA | FF, UTK, CelebA | GR | C, Sh, SE | 7.5 |
| 53 | FairDeDup | Data (pre) | CLIP | FF, FACET | GRA | C, SE, U | 6.0 |
| 37 | FairerCLIP | Projection (test) | CLIP | FF, CelebA, other | GR | C | 7.0 |
| 35 | MPR/MOPR | Re-ranking (rank) | CLIP | CelebA, UTK, Occ | GRAI | C, I, U | 7.5 |
| 54 | SFID | Projection (test) | CLIP+XVLM | FF, FACET, F30K | G | C, U | 8.0 |
| 12 | So-B-IT audit | Evaluation (–) | CLIP var. | FF | GRI | C, I, SE | 3.5 |
| 55 | SocialCounterfactuals | Data (train) | CLIP+ALIP+FLAVA | SCF, PATA, other | GRPI | C, Sh, I, U | 6.0 |
| 38 | CABIN | Projection (test) | CLIP | FF, FACET, PATA, F30K, COCO, other | GRA | C, U | 8.0 |
| 56 | CLIP-DEB | Adapter (train) | CLIP | FF, UTK, FACET | GRA | C, Sh, U | 7.0 |
| 57 | Pruning the Paradox | Head editing (test) | CLIP var. | FF, SCF | GR | C | 4.5 |
| 29 | SANER | Prompt (train) | CLIP+BLIP | FF, PATA, FACET | GRA | C, SE | 6.0 |
| 58 | Target Bias | Adapter (train) | CLIP | FF | G | C | 5.5 |
| 27 | Closed-form | Projection (test) | CLIP+BLIP | COCO, F30K, CelebA, FACET | GSAI | C, I, U | 8.0 |
| 59 | DebiasLens | Sparse latent (test) | CLIP | FF | G | C | 5.5 |
| 31 | FairLess | Evaluation (–) | CLIP+BLIP-2 | COCO | GS | C, Adv, DB, U | 7.5 |
| 19 | Neural interventions | Head editing (test) | CLIP | SISPI, FF, COCO, F30K | GRI | C, I, SE, U | 7.0 |
| 60 | RG-TTA | Test-time adapt. (test) | CLIP+BLIP | FF, UTK, FACET | GRAI | C, Sh, I, U | 6.0 |
| 61 | SEM | Sparse latent (test) | CLIP | FF, UTK, CelebA | GR | C, U | 6.0 |
| 62 | SPD | Projection (test) | CLIP+XVLM | FF, FACET, F30K | GR | C, U | 8.0 |
| 63 | W4D | Prompt (test) | CLIP | FF, UTK, CelebA, FACET | GRS | C | 7.5 |
| 64 | WRING | Projection (test) | CLIP | FF, CelebA, other | GR | C, SE | 7.0 |

---

## 7. Quality assessment

Scored **Yes 1 / Partial 0.5 / No 0** (max 8); reported only, never used to exclude. Unreported items score 0.

| Item | Criterion |
|------|-----------|
| Q1 | Method reproducible |
| Q2 | Attributes/groups defined |
| Q3 | Fairness metrics defined |
| Q4 | Compared to base model + ≥1 other debiasing method |
| Q5 | Retrieval-utility cost reported |
| Q6 | More than one dataset/benchmark |
| Q7 | Variance / seeds / statistical test |
| Q8 | Code or model released |

**Summary.** Scores range **3.5–8.0**, median **6.75**. Every study defines its groups (Q2) and names a fairness metric (Q3). Weakest item is repeated runs (Q7): only 8 report variance, 3 partly. 14 release code (3 partly). For utility (Q5): 16 report it on retrieval, 9 only on classification accuracy, 1 none. Per-study totals are in the extraction table (QA column).

---

## 8. Certainty of key findings (adapted GRADE)

| Finding | Studies | Certainty | Main reason for downgrading |
|---------|---------|-----------|------------------------------|
| Debiasing lowers skew on the benchmark it is tuned on | 21 | Moderate | Self-reported; 6/21 report variance |
| Most methods cost fewer than three recall points | 12 | Moderate | Only 12 report both; some utility gains confounded |
| Gains transfer poorly beyond face benchmarks | 5 | Low | Few tests; indirect comparisons |
| Debiasing one attribute can worsen another | 7 | Moderate | Direction inconsistent across studies |
| Low skew can hide attribute erasure | 4 | Low | Different settings, mostly generation |
| Independent re-tests weaken effects | 5 | Low | Few re-tests; set-ups differ |
| No proposed method is tested under attack | 26 | High | Absence checked in every study |
| Fair retrieval can be broken by attacks | 2 | Low | Two studies, white-box or tuned attacks |

---

## 9. PRISMA 2020 checklist (item → where reported)

| # | Item | Location |
|---|------|----------|
| 1 | Title | Title |
| 2 | Abstract | Abstract |
| 3 | Rationale | Introduction |
| 4 | Objectives | Introduction (RQ1–RQ5) |
| 5 | Eligibility criteria | Research Method / Table I / §2 here |
| 6 | Information sources | Research Method / §3 here |
| 7 | Search strategy | Research Method / §3 here |
| 8 | Selection process | Research Method / §4 here |
| 9 | Data collection process | Research Method / §6 here |
| 10 | Data items | Research Method / §6 here |
| 11 | Study risk of bias | Research Method (Quality Assessment) / §7 here |
| 12 | Effect measures | Research Method (relative reduction; recall shift) |
| 13 | Synthesis methods | Research Method (narrative synthesis) |
| 14 | Reporting bias assessment | Research Method / Discussion |
| 15 | Certainty assessment | Adapted GRADE / §8 here |
| 16 | Study selection | Results (Fig. 1 PRISMA) / §5 here |
| 17 | Study characteristics | Results (Table II) / §6 here |
| 18 | Risk of bias in studies | Results (QA) / §7 here |
| 19 | Results of individual studies | Results / extraction table |
| 20 | Results of syntheses | Results (RQ1–RQ5) |
| 21 | Reporting biases | Discussion |
| 22 | Certainty of evidence | §8 here |
| 23 | Discussion (summary, limitations, implications) | Discussion; Threats to Validity |
| 24 | Registration & protocol | Not registered; protocol fixed 2026-12-13 (§1 here) |
| 25 | Support / funding | Declarations |
| 26 | Competing interests | Declarations |
| 27 | Availability of data, code, materials | Data Availability / replication package |

---

## 10. Data availability

The full search log, screening decisions, complete extraction table, per-item QA scores, and PRISMA checklist are released as a replication package (OSF or GitHub); a link is included in the paper. Narrative synthesis only; no meta-analysis (heterogeneous metrics).
