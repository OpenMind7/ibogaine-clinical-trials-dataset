# Ibogaine Clinical Trials — Open Dataset (2026)

An open, machine-readable dataset of registered **ibogaine** clinical trials, sourced directly from the U.S. National Library of Medicine's [ClinicalTrials.gov API v2](https://clinicaltrials.gov/data-api/api). Rebuilt from primary registry data — no third-party claims, no efficacy assertions.

- **Source:** ClinicalTrials.gov API v2 (`query.term=ibogaine`)
- **Retrieved:** 2026-07-30
- **Records:** 9 studies
- **Data:** [`data/ibogaine-trials.json`](data/ibogaine-trials.json) · License: [CC0 1.0](LICENSE) (public-domain registry data)

## Snapshot analysis (2026-07-30)
- **9** registered ibogaine studies. **3** currently active or recruiting.
- **By status:** COMPLETED (3), UNKNOWN (1), ACTIVE_NOT_RECRUITING (2), RECRUITING (1), WITHDRAWN (2)
- **By phase:** PHASE2 (3), N/A (5), PHASE1/PHASE2 (1)
- Conditions studied span opioid/substance-use disorders, alcohol use disorder, PTSD, and traumatic brain injury.

## The trials
| NCT ID | Title | Status | Phase | Conditions |
|---|---|---|---|---|
| [NCT04003948](https://clinicaltrials.gov/study/NCT04003948) | Preliminary Efficacy and Safety of Ibogaine in the Treatment | COMPLETED | PHASE2 | Drug Dependence, Drug Use Disorders |
| [NCT05516823](https://clinicaltrials.gov/study/NCT05516823) | Personality and Drug Use | UNKNOWN | N/A | No Conditions Study Focus on Substance Use and Personality |
| [NCT03380728](https://clinicaltrials.gov/study/NCT03380728) | Ibogaine in the Treatment of Alcoholism: an Open-label Escal | COMPLETED | PHASE2 | Alcoholism |
| [NCT05029401](https://clinicaltrials.gov/study/NCT05029401) | A Study of Oral Ibogaine in Opioid Withdrawal | COMPLETED | PHASE1/PHASE2 | Opiate Withdrawal Syndrome |
| [NCT07717866](https://clinicaltrials.gov/study/NCT07717866) | Trifecta Research Study | ACTIVE_NOT_RECRUITING | N/A | PTSD - Post Traumatic Stress Disorder, Cognitive Dysfunction |
| [NCT04313712](https://clinicaltrials.gov/study/NCT04313712) | Pre-post Evaluation of the Safety and Efficacy of Ibogaine-M | ACTIVE_NOT_RECRUITING | N/A | Blast or Combat Exposure, Head Injury Trauma |
| [NCT07226570](https://clinicaltrials.gov/study/NCT07226570) | Mapping Ibogaine Neural Dynamics in Opioid Use Disorder | RECRUITING | N/A | Opioid Use Disorder (OUD) |
| [NCT05180149](https://clinicaltrials.gov/study/NCT05180149) | Personality and Drug Use (PDU) | WITHDRAWN | N/A | Personality |
| [NCT06810765](https://clinicaltrials.gov/study/NCT06810765) | Trifecta Research Study | WITHDRAWN | PHASE2 | PTSD - Post Traumatic Stress Disorder, Cognitive Dysfunction |

## Live companion tracker
A continuously-updated, human-readable view of this same ClinicalTrials.gov source — with search, condition filters, and structured `MedicalStudy` schema — is maintained here: **[MindScape Retreat — Ibogaine Clinical Trials Tracker](https://www.mindscaperetreat.com/ibogaine-clinical-trials-2026)**.

## Methodology
Pulled via the public API v2 endpoint, retaining only primary registry fields (NCT ID, title, status, phase, conditions, lead sponsor, start date, canonical URL). No records were added, removed, or editorialized. Re-run the query to reproduce.

## Disclaimer
This dataset documents *research registrations only*. Ibogaine is investigational and not FDA-approved for any indication; several listed studies are completed, withdrawn, or of unknown status. Nothing here is medical advice.
