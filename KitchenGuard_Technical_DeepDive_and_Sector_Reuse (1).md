# KitchenGuard: Technical Deep Dive (How Each USP Is Built) + Reuse Across Sectors
*Prepared 25 Nov 2026. Technical design for founders and engineers, explained simply where possible. Assumptions: small team, cloud-hosted in the UAE, start with Dubai restaurants, then reuse the same engine for other sectors. Tools named are examples; choose based on cost and team skills. Platform access (Google, delivery apps, social) must follow each platform's terms and official APIs.*

---

## 0. The core idea: one "signal engine", many sectors
KitchenGuard is really a **Risk Signal Engine**:
```
 Public & private signals  →  Understand (AI)  →  Link to cause  →  Act & prove  →  Report
 (reviews, logs, sensors)     (classify, score)    (dish, shift,     (alerts, tasks,  (inspection pack,
                                                    supplier)          photos)         dashboards)
```
Swap the **taxonomy** (what counts as a risk) and **rule pack** (which regulator), and the same engine becomes:
**KitchenGuard** (restaurants) · **PatientVoice** (clinics) · **HostGuard/Hotel** (hospitality) · **SchoolReady signals** (schools) · **ShelfCheck** (retail) · **PublicPulse** (regulators).

---

## 1. System architecture
```
┌──────────────── Ingestion layer ────────────────┐
│ Google Business Profile API │ Delivery apps*    │
│ Social (IG/FB/TikTok)*      │ WhatsApp inbound  │
│ Phone checklists (QR)       │ IoT temp sensors  │
│ POS (Foodics etc.)          │ Supplier invoices │
└───────────────┬─────────────────────────────────┘
                ▼  (queue: Kafka / AWS SQS / Redis Streams)
┌──────────────── Processing layer ───────────────┐
│ 1 Language ID + translation                      │
│ 2 Risk classifier (multilingual)                 │
│ 3 Entity extraction (dish, time, symptom, staff) │
│ 4 De-dupe + reviewer credibility                 │
│ 5 Pattern / outbreak detector                    │
│ 6 Root-cause linker (POS, logs, suppliers)       │
│ 7 Risk scoring (outlet, dish, supplier)          │
└───────────────┬─────────────────────────────────┘
                ▼
┌──────────────── Action layer ───────────────────┐
│ Alert router (WhatsApp/email) │ Task engine     │
│ Reply drafter (LLM)           │ Checklist app   │
│ Evidence vault (tamper-proof) │ Inspection pack │
└───────────────┬─────────────────────────────────┘
                ▼
┌──────────────── Data & insight layer ───────────┐
│ PostgreSQL (core) │ TimescaleDB (sensors)       │
│ Object storage (photos) │ Vector DB (search)    │
│ Dashboards & benchmarks │ Model monitoring      │
└──────────────────────────────────────────────────┘
* only via official APIs / permitted access / client exports
```
**Hosting:** UAE region (Azure UAE North / AWS me-central-1 / Core42). **Back end:** Python (FastAPI) + workers (Celery). **Front end:** Next.js web + mobile web app (PWA). **Messaging:** WhatsApp Business API (Meta Cloud API via a BSP).

---

## 2. USP-by-USP technical build

### USP 1: All reviews in one place
| Item | Detail |
|---|---|
| **Function** | Pull every review and mention for each outlet into one stream |
| **Data sources** | Google Business Profile API (owner-authorised OAuth; reviews + replies); delivery apps (partner APIs if available, else owner CSV export or email-forward parsing); Instagram/Facebook Graph API (comments on own posts); TripAdvisor (partner/export) |
| **How** | Connector per source → normalise to one schema → poll every 5-15 min (Google) or webhook where available |
| **Schema (core)** | `signal_id, source, outlet_id, author_hash, text, rating, language, created_at, url` |
| **Hard parts** | Not every platform gives an API; handle with legal exports; never scrape against terms |
| **Effort** | Medium (Google first, others gradually) |

### USP 2: Many languages (incl. Gulf Arabic, Hindi/Urdu, Tagalog, Russian)
| Item | Detail |
|---|---|
| **Function** | Understand reviews in any common UAE language and dialect |
| **How** | (1) Language ID (fastText lid.176 or CLD3). (2) Multilingual classifier directly on original text (XLM-RoBERTa / multilingual-E5 fine-tuned), so no translation loss. (3) LLM fallback (UAE-region GPT/Claude, or Jais for Arabic) for low-confidence cases. (4) Translate to English only for display |
| **Arabizi** (Arabic in Latin letters, "akel kan khayes") | Small transliteration step + examples in training data |
| **Training data** | Label 3-5k real Dubai reviews (balanced across languages) with a food-safety expert |
| **Quality target** | Recall on "Critical" ≥ 95% (miss almost nothing), precision ≥ 70% (some false alarms OK) |
| **Effort** | Medium-High (data labelling is the main work) |

### USP 3: Reads between the lines (hidden warnings)
| Item | Detail |
|---|---|
| **Function** | Catch indirect signals: "stomach wasn't happy", "spent the night in the bathroom", "chicken was pink", "found something in my biryani" |
| **How** | Two layers: **(a) Taxonomy-guided classifier** with labels: illness, foreign object, pests, temperature/undercooked, spoilage/smell, staff hygiene, cross-contamination/allergen, cleanliness. **(b) LLM reasoning prompt** with the food-safety taxonomy + few-shot examples for borderline cases, returning JSON: `{category, severity, evidence_quote, confidence}` |
| **Entity extraction** | Dish ("shawarma"), time ("last night", "Friday lunch"), symptom ("vomiting"), party size, order channel. Use LLM function-calling + date normaliser |
| **Guardrails** | Always show the exact quote that triggered the flag; human confirms severity |
| **Effort** | Medium |

### USP 4: Spots outbreak patterns
| Item | Detail |
|---|---|
| **Function** | Detect clusters: several mild complaints about the same dish, outlet or period, even if no single review is critical |
| **How** | (1) Map each signal to `(outlet, dish, date_window)`. (2) **Baseline model** per outlet: normal weekly rate of illness-type mentions (Poisson/negative binomial). (3) **Alert** when observed > expected with significance (e.g. Poisson p < 0.01, or CUSUM / EWMA control charts). (4) **Cross-outlet clustering**: same dish or same supplier across outlets within 72h → group-level alert. (5) Semantic grouping of similar complaints with embeddings + HDBSCAN |
| **Output** | "Cluster: 3 illness mentions linked to chicken shawarma, JLT + Marina, 48h, likely common supplier batch" |
| **Effort** | Medium (statistics simple; needs enough history) |

### USP 5: Dish and supplier tracing
| Item | Detail |
|---|---|
| **Function** | Link complaints to dish → recipe → ingredient batch → supplier delivery → shift |
| **Data** | POS order lines (Foodics/other POS API): dish, time, outlet; supplier deliveries (photo of invoice/delivery note → OCR); recipe-ingredient map (one-time setup); staff shift roster (CSV or HR system) |
| **How** | Build a small **knowledge graph**: `Dish –uses→ Ingredient –from→ Delivery(batch, date, supplier)`, `Order –at→ Shift`. When a complaint mentions a dish + time, query graph for deliveries used in that window and shifts on duty. Rank likely causes by overlap across complaints |
| **Tools** | PostgreSQL with relational joins (enough at start) or Neo4j later; OCR: Azure Document Intelligence / Google Document AI |
| **Effort** | High (needs POS + supplier data) → **Version 2/3** |

### USP 6: Risk score per outlet
| Item | Detail |
|---|---|
| **Function** | Weekly 0-100 score per outlet and per group |
| **Inputs (features)** | Critical/warning signals (weighted by recency, credibility), checklist completion %, temperature excursions, pest-control overdue, certificate expiries, past inspection grade (entered by client), cluster alerts |
| **How** | Start with a **transparent weighted formula** (explainable). Later: gradient-boosted model (XGBoost) trained on outcomes (inspection grades/visits reported by clients) with SHAP explanations |
| **Output** | "Marina: 72/100 (↑12). Main drivers: 2 illness mentions, freezer log missed 3 days" |
| **Effort** | Low (formula) → Medium (ML) |

### USP 7: Inspection-risk forecast
| Item | Detail |
|---|---|
| **Function** | Estimate which outlet is most likely to be inspected or found non-compliant next |
| **How** | Survival / hazard model (time-to-next-inspection) using: signal volume, critical flags, time since last inspection, previous grade, outlet type. Train on anonymised outcomes reported by clients |
| **Guardrail** | Always "estimated risk"; never claim to know Dubai Municipality's internal model |
| **Effort** | Medium-High (needs outcome data over months) → **later** |

### USP 8: Smart temperature sensors
| Item | Detail |
|---|---|
| **Function** | Automatic fridge/freezer temperature logs + alerts |
| **Hardware** | Low-cost BLE or LoRaWAN probes (e.g. Bluetooth sensors + a small gateway or a phone/tablet as gateway); battery 1-2 years |
| **Data flow** | Sensor → gateway → MQTT → time-series DB (TimescaleDB) → rule engine |
| **Rules** | Alert if > 5°C (chiller) or > -18°C (freezer) for > X minutes (thresholds configurable per Dubai Food Code); door-open pattern detection |
| **Proof** | Every reading hashed into the evidence vault (USP 12) |
| **Effort** | Medium (hardware logistics); optional add-on |

### USP 9: 3-minute phone checklists (QR, no app)
| Item | Detail |
|---|---|
| **Function** | Staff scan a QR on each fridge/area → quick form → photo → done |
| **How** | PWA (Progressive Web App) opened by QR; offline mode (IndexedDB) for weak signal; each QR = location ID; forms defined in JSON (configurable per outlet) |
| **Smart touches** | Photo of thermometer display → OCR reads the number (vision model); auto-timestamp + GPS/Wi-Fi check to confirm on-site; reminder if not done by deadline |
| **Effort** | Low-Medium |

### USP 10: Staff's own language
| Item | Detail |
|---|---|
| **Function** | Checklists, reminders and training in Hindi, Malayalam, Tamil, Tagalog, Bengali, Urdu, Nepali, Arabic, English |
| **How** | i18n framework (e.g. i18next); pre-translated checklist library reviewed by native speakers; **voice option**: staff speak an answer → speech-to-text (Whisper-class model) → structured field; text-to-speech for instructions |
| **Effort** | Low-Medium (translation review is the work) |

### USP 11: WhatsApp-first
| Item | Detail |
|---|---|
| **Function** | Alerts, tasks, checklist links and confirmations on WhatsApp |
| **How** | Meta WhatsApp Cloud API (via a BSP); approved message templates for alerts; interactive buttons ("Acknowledge", "Assign to PIC", "Fixed + photo"); conversation state stored server-side |
| **Routing** | Escalation ladder: PIC → outlet manager (10 min) → ops/QHSE (30 min) if not acknowledged |
| **Cost note** | Template messages are charged per conversation; budget it into pricing |
| **Effort** | Low-Medium |

### USP 12: Tamper-proof records
| Item | Detail |
|---|---|
| **Function** | Logs, photos and fixes can't be secretly changed later |
| **How** | **Append-only event log** (no updates/deletes; corrections are new entries); each record stores SHA-256 hash of its content + previous hash (**hash chain**); daily **Merkle root** anchored to an external timestamp service (RFC 3161 TSA) or written to immutable storage (S3 Object Lock / Azure immutable blob); photos keep original EXIF + server timestamp |
| **Verification** | "Verify record" button recomputes hashes, so an inspector or auditor can check integrity |
| **Effort** | Medium (simple to build; strong selling point) |

### USP 13: One-click inspection pack
| Item | Detail |
|---|---|
| **Function** | PDF/web pack: last 90 days logs, sensor charts, critical signals + fixes, certificates, pest control, training |
| **How** | Template engine (HTML → PDF via headless Chrome); sections mapped to the Dubai Food Code / FoodWatch structure; QR on each page linking to verifiable records |
| **Effort** | Low |

### USP 14: Evidence against false claims
| Item | Detail |
|---|---|
| **Function** | When a review claims illness, assemble that day's proof: temperatures, cleaning, supplier batch, staff health checks, other orders of the same dish with no complaints |
| **How** | Query evidence vault + POS for the review's date/dish → "Incident evidence report"; reviewer credibility signals (account age, review history; only data the platform provides) |
| **Use** | Support an honest reply or a report through the platform's official dispute process. **Never** pressure reviewers or remove genuine reviews |
| **Effort** | Medium (depends on USP 5 data) |

### USP 15: Honest reply drafts
| Item | Detail |
|---|---|
| **Function** | Draft replies in the reviewer's language |
| **How** | LLM with a **policy prompt**: no admitting legal liability, no denial without evidence, invite private contact, mention corrective action if verified; brand tone settings; manager approves; posting via Google API |
| **Effort** | Low |

### USP 16: Benchmarking
| Item | Detail |
|---|---|
| **Function** | "Your outlet has 2× more hygiene complaints than similar outlets in the area" |
| **How** | Aggregate **public** review signals for competitor outlets (same cuisine, area) using only data allowed under platform terms; normalise per 100 reviews; percentiles. Client data never shared; only anonymised aggregates |
| **Effort** | Medium; check platform terms carefully |

### USP 17: Works with FoodWatch
| Item | Detail |
|---|---|
| **Function** | Make official FoodWatch records easier and complete |
| **How** | Map KitchenGuard checklist fields to FoodWatch record types; export in the format FoodWatch accepts (if import exists) or produce a daily summary for the PIC to enter quickly; **ask Dubai Municipality** about integration/API options |
| **Effort** | Unknown until FoodWatch's import/API options are confirmed |

### USP 18: Certificates & training tracker
| Item | Detail |
|---|---|
| **Function** | Track PIC certificates, basic food-safety training, staff health cards; expiry alerts |
| **How** | Upload photo → OCR (name, number, expiry) → reminders 60/30/7 days before expiry; micro-quizzes in staff language |
| **Effort** | Low |

---

## 3. AI/ML model stack summary
| Task | Start (MVP) | Upgrade |
|---|---|---|
| Language ID | fastText / CLD3 | — |
| Risk classification | LLM with few-shot + rules | Fine-tuned XLM-R / multilingual-E5 classifier (cheaper, faster) + LLM for edge cases |
| Entity extraction | LLM function calling | Fine-tuned NER |
| Clustering | Embeddings + simple time windows | HDBSCAN + Poisson/CUSUM baselines |
| Risk score | Weighted formula | XGBoost + SHAP |
| Inspection forecast | — | Survival model (Cox / gradient-boosted survival) |
| OCR (thermometers, invoices, certificates) | Cloud OCR | Custom vision for thermometer displays |
| Speech (staff voice input) | Whisper-class model | Fine-tune for accents |
| Reply drafting | LLM with policy prompt | Brand-specific prompt library |

**Model governance:** human-in-the-loop on every Critical flag; monthly accuracy review; drift monitoring by language; label new edge cases weekly.

---

## 4. Data model (simplified)
```
Organisation ─< Outlet ─< Location(QR: fridge, prep area)
Outlet ─< Signal(review/mention) ─< SignalLabel(category, severity, quote, confidence)
Outlet ─< Task(from signal or schedule) ─< Evidence(photo, reading, note, hash)
Outlet ─< SensorReading(time-series)
Outlet ─< Order(POS) ─< OrderLine(dish, time)
Dish ─< RecipeItem >─ Ingredient ─< Delivery(batch, supplier, date, invoice_ocr)
Staff ─< Certificate(type, expiry) ; Staff ─< Shift
EventLog(append-only, hash, prev_hash)  ← every create/correct action
```

---

## 5. Security, privacy and compliance
- **UAE hosting**, encryption at rest (AES-256) and in transit (TLS 1.2+).
- **PDPL:** data processing agreement with each client; minimise personal data (reviewer names hashed; staff data limited to name + role + certificate).
- **Role-based access:** PIC, outlet manager, QHSE, group admin, partner (consultant).
- **Audit trail:** append-only event log (USP 12).
- **Platform compliance:** official APIs only; respect rate limits and terms; no scraping behind logins.
- **Ethics:** no review removal, buying or faking; honest replies only.

---

## 6. Build roadmap (technical)
| Phase | Scope | Key tech |
|---|---|---|
| **MVP** | Google reviews, multilingual risk flags (LLM), WhatsApp alerts, reply drafts, simple dashboard | FastAPI, Postgres, LLM API, WhatsApp Cloud API |
| **V2** | QR checklists (PWA, offline), staff-language UI, tamper-proof log, inspection pack, certificate tracker | PWA, hash chain, PDF engine, OCR |
| **V3** | Outbreak detection, outlet risk score, sensors, benchmarking | Embeddings, CUSUM/Poisson, TimescaleDB, MQTT |
| **V4** | POS + supplier tracing, false-claim evidence, inspection forecast, FoodWatch export | POS APIs, knowledge graph, XGBoost/survival models |

**Team:** 1 full-stack engineer, 1 ML/data engineer, 1 food-safety expert (labelling + rules), part-time designer; later 1 IoT/integrations engineer.

---

## 7. Same USPs across different sectors (reuse map)
The engine is the same; what changes is **signals**, **risk taxonomy**, **rule pack (regulator)**, **evidence type** and **buyer**.

| USP | 🍽️ Restaurants (KitchenGuard) | 🏥 Clinics (PatientVoice) | 🏨 Hotels / Holiday homes (StayGuard/HostGuard) | 🏫 Schools (SchoolReady signals) | 🛒 Retail / Supermarkets (ShelfCheck) | 🏛️ Regulators (PublicPulse) |
|---|---|---|---|---|---|---|
| **1 All reviews in one place** | Google, delivery apps | Google, health directories, social | Google, Booking, Airbnb (official channels) | Google, parent forums, surveys | Google, social | Public reviews across thousands of businesses |
| **2 Many languages** | Diners' languages | Patients' languages | Guests' languages (Russian, Chinese, Arabic) | Parents' languages | Shoppers' languages | All |
| **3 Hidden warnings (taxonomy)** | Illness, pests, foreign object | Infection, wrong medicine, rude doctor, overcharging, unlicensed treatment | Bed bugs, mould, safety, discrimination, cleanliness | Bullying, safety, wellbeing, teaching quality | Expired goods, price-label issues, cold-chain | Sector-specific risk taxonomies |
| **4 Outbreak / cluster detection** | Same dish, 48h | Same procedure or doctor (e.g. infections after a procedure) | Same building/unit (pests, water) | Same grade/class (bullying, illness) | Same product batch | Area-wide clusters across businesses |
| **5 Cause tracing** | Dish → supplier batch | Procedure → doctor → device/sterilisation log | Room → housekeeping shift → contractor | Class → teacher → time | Product → batch → supplier → shelf | Business → owner → licence |
| **6 Risk score** | Per outlet | Per clinic / doctor | Per property / unit | Per school / phase | Per store / aisle | Per business, to rank inspections |
| **7 Inspection forecast** | Dubai Municipality visit | DHA/DoH inspection | DET inspection / Civil Defence | KHDA full vs monitoring visit | MoET price inspection | Which business to inspect next |
| **8 Sensors** | Fridges, freezers | Vaccine fridges, sterilisers | Pools, water temperature (Legionella), fire panels | Air quality, classroom temperature | Chillers, freezers | Smart-city sensors |
| **9 Phone checklists** | Hygiene checks | Infection control, waste (WasteTrail) | Housekeeping, safety rounds | Safeguarding, fire drills | Shelf/label checks | Inspector mobile forms |
| **10 Staff language** | Kitchen staff | Nurses, cleaners | Housekeeping | Support staff | Shelf staff | Inspectors (Arabic/English) |
| **11 WhatsApp-first** | Managers, PIC | Clinic managers | Property managers, hosts | Principals, leads | Store managers | Inspectors' tasks |
| **12 Tamper-proof records** | Food logs | Waste, sterilisation, consent logs | Safety and cleaning logs | Evidence for inspection | Price/label photos | Inspection evidence |
| **13 One-click pack** | Dubai Municipality/FoodWatch | DHA/DoH inspection | DET / Civil Defence | KHDA evidence room | MoET inspection | Case file |
| **14 False-claim evidence** | Proof the kitchen was safe that day | Proof of correct procedure/consent | Proof of cleaning/maintenance | Proof of safeguarding actions | Proof of correct labels/prices | Due-process evidence |
| **15 Reply drafts** | Diners | Patients (careful; no medical details) | Guests | Parents | Shoppers | Public communications |
| **16 Benchmarking** | Vs nearby restaurants | Vs similar clinics | Vs nearby hotels/units | Vs similar-rated schools | Vs nearby stores | City-wide league tables |
| **17 Regulator platform link** | FoodWatch | NABIDH/Malaffi, Sheryan | DET holiday-home system | KHDA SEF | MoET systems | Internal inspection systems |
| **18 Certificates tracker** | PIC, food handler | Doctor/nurse licences, CPD (CPD Wallet) | Staff permits, pool licences | Teacher licences | Staff health cards | Inspector certifications |

### What changes per sector (configuration, not new code)
| Layer | How to configure |
|---|---|
| **Taxonomy** | YAML/JSON file of categories + severity + examples per sector |
| **Rule pack** | Regulator requirements as checklists and thresholds (Dubai Food Code, DHA standards, KHDA framework, DET rules) |
| **Connectors** | Turn on the right sources (delivery apps vs booking sites vs health directories) |
| **Evidence templates** | Inspection-pack layout per regulator |
| **Privacy level** | Health and school data = stricter (no personal data in AI prompts; on-prem option) |

---

## 8. Biggest technical risks and fixes
| Risk | Fix |
|---|---|
| Missing a real critical review | Optimise for **recall**; human review of all Critical + random sample of "OK" |
| Too many false alarms | Severity thresholds per client; feedback buttons retrain the model |
| Platform API limits/changes | Multiple connectors; client exports; never depend on scraping |
| LLM cost at scale | Use fine-tuned small classifier first; LLM only for uncertain cases |
| Little data for outbreak/forecast models | Start rule-based; collect outcomes from clients; upgrade later |
| Arabic dialects / Arabizi | Dedicated labelled set; Jais/Arabic models for fallback |
| Tamper-proof claims challenged | Use standard methods (hash chain + RFC 3161 timestamps + immutable storage); document them |

---

## 9. What to build first (to prove the strongest USPs)
1. **Multilingual hidden-warning detection** (USP 2+3): the core "wow" in demos.
2. **WhatsApp alerts with escalation** (USP 11).
3. **Tamper-proof checklist log + inspection pack** (USP 9, 12, 13): the reason to keep paying.
4. **Cluster detection** (USP 4): the unique differentiator once data builds up.
