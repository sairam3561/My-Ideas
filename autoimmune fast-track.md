# Plan: fast-track diagnosis service for autoimmune disease (UAE)

**Prepared:** 1 December 2026
**Working name:** FastTrack Autoimmune (placeholder)

This plan covers the autoimmune idea ("Opening 2"). All prices, costs and market figures marked *assumption* are my estimates and must be tested before you spend money on them.

---

## 1. Problem statement

**People with autoimmune rheumatic diseases in the UAE wait too long for a diagnosis, and the delay causes permanent damage.**

- **The delay is long.** A Dubai rheumatologist reports an average 14 months from first symptoms to diagnosis, and 4 more months before proper treatment starts [1].
- **Early treatment matters.** For rheumatoid arthritis, starting treatment within 12 weeks of first symptoms gives a much better chance of remission and less need for expensive biologic drugs [2].
- **Specialists are few.** Arab countries average 0.84 rheumatologists per 100,000 people [3]. The UAE's rheumatology society has just over 70 members [4].
- **The first doctor often misses it.** In UAE clinics, inflammatory arthritis is only about 3% of joint and muscle complaints; most are back pain and worn knees [4]. The rare serious cases get lost among the common ones.
- **The diseases are common enough to matter.** Lupus affects about 103 per 100,000 native Arabs in the UAE [5]. A hospital study estimated rheumatoid arthritis at 2.72% in its Emirati patient group [6].
- **The drugs are expensive.** The UAE market for immune-disease biologics is estimated at USD 320–380M in 2026 [7].

**Who has the problem:** adults with months of unexplained joint pain, stiffness, rashes or fatigue; family doctors who are unsure when to refer; insurers who pay for late-stage treatment.

---

## 2. Solution

A four-step pathway that takes a patient from "something is wrong" to a specialist's opinion in days.

| Step | What happens | Who does it |
|---|---|---|
| 1. Smart questionnaire | The patient answers questions on a phone, in Arabic or English. Software scores how likely an inflammatory autoimmune disease is | Software |
| 2. Targeted blood panel | Only flagged patients are tested: antibodies, inflammation markers and one gene marker (HLA-B27) | Licensed UAE lab |
| 3. Video review | A licensed rheumatologist reviews the answers and results and sees the patient by video | Rheumatologist |
| 4. Clear report | The patient and their own doctor get a diagnosis, or a next step, in writing | Rheumatologist |

**Design rules that keep it safe:**
- **The doctor decides, not the software.** The questionnaire only sorts patients by urgency.
- **Test only after the questionnaire flags someone.** One common antibody test is positive in about 13% of healthy people at a standard cut-off [8], so testing everyone would create false alarms.
- **Start with scoring that doctors can inspect.** A published European symptom checker for rheumatology shows the approach can work, and also shows the pitfalls of biased test groups [9].

---

## 3. What you need

### People
| Role | Why | How to start cheaply |
|---|---|---|
| Rheumatologist (clinical lead) | Designs the pathway, signs reports | Part-time, paid per consultation; a salaried one costs about AED 54–78K a month [10] |
| Software builder | Questionnaire, booking, reports | Founder or contractor |
| Care coordinator | Books labs and visits, answers patients | One person |
| Regulatory adviser | Licences and device classification | Part-time consultant |

### Partners
- **A licensed lab** that can run antibody panels and the gene marker. One Dubai lab lists a joint-disease panel at AED 700 [11].
- **A licensed telehealth clinic** to operate under at the start, instead of getting your own licence first.
- **Referral sources:** family-doctor clinics and existing telehealth companies.

### Licences and rules
| Topic | What applies |
|---|---|
| Video consultations | In Dubai, facilities providing telehealth need a health-authority licence and platform approval [12]. In Abu Dhabi, the doctor must be credentialed by a facility that holds a telemedicine licence [13] |
| Gene test | The Human Genome Law requires informed consent and counselling by a specialist after results [14]. Samples cannot leave the UAE without approval [15] |
| Questionnaire software | Software that helps diagnose can count as a medical device; ask the federal drug regulator for a classification first [16] |
| Patient data | Health data must be stored in the UAE [12] |
| Prescriptions | Controlled medicines cannot be prescribed remotely [17] |

### Technology
- Questionnaire and scoring, booking, secure video, report generator, all hosted in the UAE.
- Use an existing approved video platform through the partner clinic at first.

### Money (assumption)
About AED 400–700K to reach the first 100 paying patients: software AED 150–250K, legal and licensing AED 60–120K, marketing AED 80–150K, pilot clinical costs and running costs for the rest.

---

## 4. Market estimate

These are rough estimates built step by step so you can change any input.

| Step | Figure | Basis |
|---|---|---|
| UAE population | 11.57 million | Published estimate [18] |
| New cases of autoimmune rheumatic disease per year | about 4,600–6,900 | *Assumption:* 40–60 new cases per 100,000 people per year |
| People with suspicious symptoms worth checking | about 37,000–55,000 a year | *Assumption:* 8 people checked for each confirmed case |
| Price per pathway | AED 1,250 | *Assumption;* a clinic visit plus panel costs about AED 1,100–1,500 today [11][19] |
| **Serviceable market, UAE** | **AED 46–69M a year (USD 13–19M)** | Rows above multiplied |
| Realistic early share | about 1,400 patients, AED 1.7M a year | *Assumption:* 3% of the mid-point |
| Needed for USD 1M revenue | about 2,900 patients a year | About 6% of the mid-point |

**Two cautions on these numbers:**
- **The UAE population is young and about 64% male** [18]. Autoimmune diseases mostly affect women (lupus in the UAE is 27 women to 1 man [4]), so the UAE may have fewer cases per person than Western countries. A UK study found about 1 in 10 people has some autoimmune disease [20]; do not apply that figure directly here.
- **My incidence and "8 checked per case" inputs are not from UAE studies.** Confirm them with a rheumatologist.

**Growth beyond the UAE:** the same specialist shortage exists across Arab countries [3].

### Unit economics per patient (assumption)
| Item | AED |
|---|---|
| Price | 1,250 |
| Lab panel (negotiated below the AED 700 list price) | −400 |
| Rheumatologist time | −300 |
| Coordinator and support | −80 |
| Technology and payment fees | −50 |
| **Margin** | **420 (about 34%)** |

Home blood collection would be an add-on; UAE labs charge about AED 100–200 for it [21].

---

## 5. Who pays, and how to reach them

| Customer | Why they pay | How to reach them |
|---|---|---|
| Patients (start here) | Speed and a clear answer | Arabic and English content on symptoms; patient groups |
| Family-doctor clinics and telehealth firms | A specialist pathway they lack | Offer it under their brand; TruDoc and Altibbi are the large regional players [22] |
| Employers and insurers (later) | Lower long-term costs | Pilot with outcome data; a US autoimmune care company reports about USD 5,200 saved per patient a year [23] |

In Dubai, licensed insurers are expected to reimburse telehealth that meets the standard [17]. Confirm this with each insurer.

---

## 6. Competition

| Player | What they do | Gap left |
|---|---|---|
| Hospital clinics | An Abu Dhabi hospital opened a lupus clinic in August 2026 [24] | Patients still need to be referred there first |
| General telehealth (TruDoc, Altibbi, Okadoc) | Video visits with general doctors [22] | No autoimmune pathway that I found |
| WellTheory (US) | Autoimmune care for employers [23] | Not in the UAE |
| Rheumatic? (Europe) | Symptom checker only [9] | No lab or doctor attached |

I found no UAE service that combines all four steps. This is a web search, not proof.

---

## 7. Risks

| Risk | Response |
|---|---|
| False alarms worry healthy people | Test only flagged patients; the doctor explains every result |
| Missed cases | State clearly that the questionnaire is not a diagnosis; make it easy to book a doctor regardless of the score |
| Regulator treats the questionnaire as a medical device | Get a classification early; keep scoring simple and documented |
| Insurers do not pay | Start with self-pay; build outcome data for insurers |
| Too few rheumatologists to hire | Pay per consultation; use each doctor's time only for flagged patients |
| A hospital or telehealth firm copies it | Move first on referral partners and Arabic content |
| Patients cannot afford AED 1,250 | Offer the questionnaire free and the lab step alone at a lower price |

---

## 8. First 90 days

Treat each stage as a gate: move on only when the exit test is met.

### Days 1–30: check the need
- Recruit a rheumatologist as clinical lead.
- Interview 10 patients, 10 family doctors, 3 labs and 2 insurers.
- Ask the Dubai and Abu Dhabi health authorities which licence route applies.
- **Exit test:** a rheumatologist has joined, and at least 5 family doctors say they would refer patients.

### Days 31–60: build the smallest version
- Build the questionnaire with the clinical lead.
- Sign a lab and a licensed partner clinic.
- Run 20 patients through the pathway by hand.
- **Exit test:** 20 patients completed, with the time from first contact to specialist review measured.

### Days 61–90: first paying patients
- Charge for the pathway.
- Sign 3 referral partners.
- Request the device classification.
- Apply to Hub71's Life Sciences programme; the listed deadline for the next cohort is February 2027 [25].
- **Exit test:** 30 paying patients and one referral partner sending patients regularly.

**Stop if:** no rheumatologist will join, or fewer than 10 of the first 50 people who finish the questionnaire agree to pay for the next step.

---

## 9. What to measure

- Days from first contact to specialist review.
- Share of flagged patients who turn out to have an autoimmune disease.
- Cost to find one confirmed case.
- Number of referral partners sending patients each month.

---

## 10. What I could not verify

- New-case rates for these diseases in the UAE; my figures are assumptions.
- Whether any UAE company already offers this full pathway.
- Whether insurers will reimburse the bundle.
- How the regulator will classify the questionnaire.
- The cost of biologic drugs per patient in the UAE.
- I could not open several official regulator documents directly; the licensing points come from search excerpts and legal summaries.

---

## Sources

1. The Rheumatologist, practice in Dubai (2023) — https://www.the-rheumatologist.org/article/challenges-and-joys-of-practice-in-dubai/?singlepage=1
2. Diagnostic and therapeutic delay in rheumatoid arthritis — https://pmc.ncbi.nlm.nih.gov/articles/PMC8281185/ ; early identification and cost — https://www.sciencedirect.com/science/article/abs/pii/S0003496724665672
3. Rheumatology workforce in Arab countries — https://pubmed.ncbi.nlm.nih.gov/37624401/
4. Rheumatic Disease History in the UAE — https://link.springer.com/chapter/10.1007/978-981-96-0523-1_33 ; Rheumatic Diseases in the UAE — https://link.springer.com/chapter/10.1007/978-981-92-0967-5_19
5. Lupus prevalence among native Arabs in the UAE — https://scite.ai/reports/incidence-and-prevalence-of-systemic-zO1RmK
6. Rheumatoid arthritis in an Emirati cohort — https://pmc.ncbi.nlm.nih.gov/articles/PMC6778867/
7. UAE immunology and biologics market report — https://www.bionixus.com/market-reports/uae-immunology-biologics-market-report
8. Antinuclear antibodies in healthy individuals — https://pubmed.ncbi.nlm.nih.gov/9324014/
9. Rheumatic? symptom checker studies — https://pmc.ncbi.nlm.nih.gov/articles/PMC10152040/ ; https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1815241/full
10. Rheumatologist salaries in the UAE — https://worldsalaries.com/average-physician-rheumatology-salary-in-united-arab-emirates/ ; https://ae.indeed.com/career/rheumatologist/salaries
11. Joint-disease panel price — https://dnalabsuae.com/tests/autoimmune-panel/bone-and-joint-disease-panel-serum-test ; single test prices — https://doctorsclinicdubai.ae/blog/ana-test-dubai
12. Dubai telehealth standards (search excerpt) — https://dha.gov.ae/uploads/012023/Standards%20for%20Telehealth%20Services2023158613.pdf ; developer summary — https://sigosoft.com/blog/dha-telehealth-standards-checklist/
13. Abu Dhabi telehealth standard, legal summary — https://www.lexology.com/library/detail.aspx?g=30d90f96-c791-46fc-891c-2a964ce0b3ea
14. Human Genome Law (search excerpt) — https://uaelegislation.gov.ae/en/legislations/2195/download ; Dubai genomics lab standards — https://dha.gov.ae/uploads/012025/Standards%20for%20Genomics2025121384.pdf
15. Sample transfer rule, legal summary — https://uae.trw.co/clinical-trials-life-sciences-research-uae/
16. Software as a medical device in the UAE — https://muhami.ae/articles/samd-regulation-in-the-uae-a-quick-guide/ ; https://elendilabs.com/en/articles/uae-navigating-UAE-medical-device-registration-an-expert-interview-on-EDE-and-MOHAP-compliance-4rIaLC4s3cjPuUCEVCVY0S
17. Telemedicine rules and insurance summary — https://www.uaeexperthub.com/telemedicine-uae-rules-what-is-allowed/
18. UAE population statistics 2026 — https://www.globalmediainsight.com/blog/uae-population-statistics/ ; https://en.wikipedia.org/wiki/Demographics_of_the_United_Arab_Emirates
19. Rheumatologist consultation fees in Dubai — https://uaestories.com/rheumatologist-dubai/
20. UK study of 22 million people — https://www.ox.ac.uk/news/2023-05-06-autoimmune-disorders-found-affect-around-one-ten-people
21. Home blood collection prices — https://www.bestdochealthcare.ae/blog/home-blood-test-cost-dubai/
22. TruDoc funding and competitors — https://www.zavis.ai/intelligence/trudoc-healthcare-raises-15m-virtual-care-gcc
23. WellTheory outcomes — https://www.businesswire.com/news/home/20250424382364/en/New-WellTheory-Report-Finds-Its-Proprietary-Care-Model-Improves-Autoimmune-Symptoms-and-Outcomes-for-Employees
24. Abu Dhabi lupus clinic — https://www.abudhabihealthcareguide.com/sheikh-shakhbout-medical-city-launches-integrated-multidisciplinary-lupus-clinic/
25. Hub71+ Life Sciences programme — https://www.hub71.com/program/hub71-plus-life-sciences
