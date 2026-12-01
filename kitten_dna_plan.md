# Plan: DNA health certificate for kittens (UAE)

**Prepared:** 1 December 2026
**Working name:** PawProof (placeholder)

Everything marked *assumption* is my estimate. Test it before you spend money on it.

---

## 1. Problem statement

**People in the UAE pay thousands of dirhams for a purebred kitten with no way to know whether it carries a hidden genetic disease.**

- **Kittens are expensive.** Persian kittens in Dubai sell for about AED 1,500–3,500, and pets bought from breeders can cost AED 20,000 or more depending on breed [1].
- **Some breeds carry known disease genes.**
  - About 7% of Persians carry the gene for polycystic kidney disease [2].
  - A study found 34% of Maine Coons worldwide carried a gene linked to heart disease [3].
  - Every Scottish Fold carries the fold gene, and a single copy is enough to affect cartilage and joints [4].
- **The seller usually cannot tell.** The kitten looks healthy on the day of sale; these diseases show up later.
- **Testing is slow and foreign today.** A Dubai cat clinic sends its molecular and genetic tests to a UK lab [5]. The DNA kits on Amazon.ae ship from outside the UAE [6].
- **Vets are not confident with consumer kits.** In a US survey, most vet staff had been asked about these kits but reported limited confidence in reading the results [7].

**Who has the problem:** kitten buyers, honest breeders who cannot prove their kittens are healthy, pet shops, and vets who see the sick cats later.

---

## 2. Solution

A local service that tests a kitten's DNA for the diseases known in its breed and issues a certificate tied to its microchip.

| Step | What happens | Who does it |
|---|---|---|
| 1. Swab | A vet scans the microchip and rubs a swab inside the kitten's cheek | Partner vet clinic |
| 2. Lab test | The lab checks the DNA for that breed's known disease genes | Partner lab |
| 3. Certificate | A digital and paper certificate shows "clear", "carrier" or "at risk" for each disease | Your platform |
| 4. Check | Anyone can enter the microchip number on your website to confirm the certificate is real | Your platform |

**Why a vet must take the swab:** if the seller takes it, they could swab a different cat. The vet scanning the microchip is what makes the certificate trustworthy.

### What the test covers at launch

| Breed | Disease tested | Source |
|---|---|---|
| Persian, Exotic and related breeds | Polycystic kidney disease | [2] |
| Maine Coon | Heart disease gene | [3] |
| Ragdoll | Heart disease gene | [8] |
| Bengal, Maine Coon and others | A blood-cell enzyme deficiency that causes anaemia | [9] |
| Scottish Fold | One or two copies of the fold gene | [4] |

### Where AI helps
- Writing each report in plain Arabic and English.
- Advising breeders which cats are safe to mate.
- Answering owners' questions about a result, with a vet reviewing anything medical.

---

## 3. What you need

### People
| Role | Why | How to start cheaply |
|---|---|---|
| Vet adviser | Chooses the tests, signs off reports | Part-time |
| Founder / operator | Sells to breeders, shops and clinics | You |
| Web developer | Certificate and lookup system | Contractor |

### Partners
- **A lab.** Two routes:

| Route | How | Good | Bad |
|---|---|---|---|
| A. Foreign animal-genetics lab | Ship swabs in weekly batches | No lab setup; proven tests | Slower; each shipment of animal samples needs a ministry export permit [10] |
| B. Local animal lab | Samples stay in the UAE | Fast; no export permit | The lab must first set up and check the cat tests |

  Start with route A to test demand, then move to route B. Abu Dhabi already has labs doing DNA work on camels and horses [11].
- **5–10 vet clinics** to take swabs.
- **10 breeders and pet shops** as first customers. Some UAE catteries are registered with international cat associations and the local cat federation, which gives you a list to start from [12].

### Licences and rules
| Topic | What applies |
|---|---|
| Veterinary labs | Licensed by the federal environment ministry; a 2026 resolution sets staffing and record-keeping rules [13] |
| Veterinary services | Must be provided with a ministry-licensed vet present [13] |
| Sending samples abroad | Export permit needed, valid 30 days [10] |
| Human Genome Law | Does not apply; it covers human DNA |
| Your own company | If partner clinics take the swabs and a licensed lab runs the tests, you may only need a trading or services licence. Confirm this with the ministry |

### Technology
- A website with a certificate generator and microchip lookup.
- A simple order and tracking system for clinics.

### Money (assumption)
About AED 150–300K to reach the first 200 paid tests: website AED 40–80K, kits and pilot tests AED 30–50K, legal and licensing AED 30–60K, marketing AED 30–60K, and the vet adviser's time.

---

## 4. Market estimate

Built step by step so you can change any input.

| Step | Figure | Basis |
|---|---|---|
| Pets in the UAE | 938,000 (2024) | Euromonitor figure, reported by two outlets [14] |
| Cats | about 625,000 | Cats outnumber dogs about 2 to 1 [14] |
| Purebred cats | about 156,000 | *Assumption:* 25% of cats |
| New purebred kittens per year | about 19,000 | *Assumption:* 12% of purebred cats |
| Breeding cats tested by breeders | about 2,000 | *Assumption* |
| Price per test | AED 450 | *Assumption;* a leading foreign kit costs about AED 550–580 before shipping [15] |
| **Whole UAE market if every kitten were tested** | **about AED 9.5M a year (USD 2.6M)** | Rows above multiplied |
| Realistic early share (5%) | about 1,050 tests, AED 0.47M a year | *Assumption* |
| Good outcome (15%) | about 3,150 tests, AED 1.4M a year | *Assumption* |
| Needed for USD 1M revenue | about 8,200 tests a year | 39% of the UAE flow |

**Reading of these numbers:** the UAE alone is a small business, not a million-dollar one. USD 1M needs three extra steps:
- **Add dogs.** Dog ownership is growing fast [14].
- **Sell in Saudi Arabia and Kuwait.** Saudi estimates vary too widely to quote, but its cat population is larger than the UAE's [16].
- **Add related tests,** such as parentage checks for breeders.

Other sources put UAE pets above 2 million [14]. If that is right, the market is about twice as large.

### Unit economics per test (assumption)
| Item | AED |
|---|---|
| Price | 450 |
| Lab cost | −150 |
| Swab kit and shipping | −40 |
| Fee to the vet clinic or seller | −60 |
| Vet review | −30 |
| Technology and payment fees | −20 |
| **Margin** | **150 (about 33%)** |

---

## 5. Who pays, and how to reach them

| Customer | Why they pay | How to reach them |
|---|---|---|
| Breeders (start here) | A certified kitten is easier to sell; testing parents avoids sick litters | Cat clubs, cat shows, direct visits |
| Pet shops | Stand out from competitors; fewer complaints | Direct sales |
| Buyers | Peace of mind before paying thousands | "Ask for the certificate" campaign online |
| Vet clinics | A new service; they already handle registration | Revenue share per swab |
| Pet insurers (later) | Better information on inherited risk | Pilot once you have volume |

**A helpful change in the rules:** Abu Dhabi now requires every cat and dog to be registered through a vet clinic, with fines since February 2026 [17]. Dubai also requires microchipping and registration [18]. Every pet now passes through a vet with a microchip, which is the moment to offer the test.

---

## 6. Competition

| Player | What they do | Your edge |
|---|---|---|
| Basepaws (owned by Zoetis) and Wisdom Panel (owned by Mars) | Home kits sold on Amazon.ae [6]; Wisdom Panel partners with Royal Canin UAE [19] | Their kits are for curious owners. Yours is a seller's certificate, with a vet-verified swab and a public lookup |
| Vet clinics sending tests abroad | Test sick cats on request [5] | You test healthy kittens before sale, at a fixed price |
| Local animal labs | Camel and horse DNA work [11] | Possible partners rather than rivals |

I found no UAE company offering a kitten DNA certificate. This is a web search, not proof. The global brands could copy the certificate idea quickly.

---

## 7. Risks

| Risk | Response |
|---|---|
| Sellers avoid testing because a bad result hurts the sale | Sell to buyers too, so they ask for it; start with breeders proud of their lines |
| Small market | Add dogs and other Gulf countries early |
| Buyers think "clear" means "never sick" | State on every certificate that it covers named genes only |
| A result is wrong | Use an established lab; re-test any "at risk" result before issuing |
| Certificate fraud | Vet scans the microchip at swab time; public lookup by chip number |
| Global brands copy you | Lock in breeders, clinics and cat clubs first |
| Scottish Fold results upset owners | Give honest guidance: all folds have the gene [4] |
| Export permits slow route A | Batch shipments; move to a local lab once demand is proven |

---

## 8. First 90 days

Treat each stage as a gate: move on only when the exit test is met.

### Days 1–30: check the demand
- Visit 15 breeders, 10 pet shops and 10 vet clinics. Ask whether they would pay AED 450 and what would stop them.
- Ask 30 recent kitten buyers whether a certificate would have changed their choice or the price they paid.
- Recruit a vet adviser.
- Get quotes from two foreign labs and one local lab.
- Ask the ministry which licence you need.
- **Exit test:** 5 sellers and 3 clinics agree to a trial.

### Days 31–60: run a manual trial
- Test 50 kittens through the partner clinics, with certificates made by hand.
- Put up a simple lookup page.
- **Exit test:** 50 tests completed, turnaround measured, and at least 20 paid for.

### Days 61–90: sell it
- Build the certificate and ordering system around what worked.
- Sign 10 sellers on a regular basis.
- Start talks with a local lab.
- **Exit test:** 100 paid tests and 3 sellers reordering.

**Stop if:** fewer than 5 of the 25 sellers you visit will trial it, and buyers say a certificate would not change what they pay.

---

## 9. What to measure

- Paid tests per month.
- Share of sellers who reorder.
- Days from swab to certificate.
- Cost to win one seller.
- Share of buyers who look up a certificate online.

---

## 10. What I could not verify

- The share of UAE cats that are purebred and the number of kittens sold each year; both are my assumptions.
- The number of breeders and pet shops selling kittens.
- Lab prices per test.
- Whether a company that only resells lab tests needs a veterinary licence.
- That no local competitor exists.
- Hub71 fit: its Life Sciences programme focuses on human health, so this idea may not match. Ask Hub71 before applying.

---

## Sources

1. Kitten prices in Dubai — https://www.petcentral.ae/blogs/news/your-complete-guide-to-pet-ownership-in-dubai ; https://kittyszone.ae/cat-grooming/cat-prices-in-dubai-a-guide-for-pet-lovers/
2. Genetic testing in cats (2024 review) — https://pmc.ncbi.nlm.nih.gov/articles/PMC11626677/
3. Heart-disease gene in Maine Coons (2008) — https://onlinelibrary.wiley.com/doi/full/10.1111/j.1939-1676.2008.0113.x
4. Scottish Fold gene — https://vgl.ucdavis.edu/test/scottish-fold
5. The Cat Vet Dubai laboratory page — https://www.thecatvet.ae/laboratory/
6. Cat DNA kits on Amazon.ae — https://www.amazon.ae/Basepaws-Health-Dental-Report-Markers/dp/B07NP4Q3Z8
7. Vet staff and consumer genetic tests (2025 survey) — https://pubmed.ncbi.nlm.nih.gov/39705811/
8. Heart-disease gene variants in Maine Coon and Ragdoll — https://pmc.ncbi.nlm.nih.gov/articles/PMC3602388/
9. Pyruvate kinase deficiency test — https://vgl.ucdavis.edu/test/pk-deficiency-cat
10. Export permit for animal samples — https://site.moccae.gov.ae/en/services/export-of-animal-samples
11. UAE animal genetics labs — https://www.uaebrc.ae/research-and-development/ ; https://asgroup.ae/advanced-genetic-centre/
12. Example of a registered UAE cattery — https://www.mcqueencats.com/ ; Emirates Feline Federation — https://www.facebook.com/FelineFederation/
13. Ministerial Resolution No. 27 of 2026 (search excerpt) — https://moccae.gov.ae/assets/download/c246a0e6/Ministerial%20Resolution%20No.%2027%20of%202026%20Concerning%20the%20Health%20and%20Technical%20Requirements%20for%20Veterinary%20Establishments%20.pdf.aspx ; summary — https://petsgo.info/blog/uae-animal-business-inspections-2026 ; licence service — https://www.moccae.gov.ae/en/services/issuanceveteinstlicen
14. Pet population — https://www.semafor.com/article/08/10/2026/uae-establishes-mandatory-pet-register-as-ownership-soars ; US agriculture department report — https://apps.fas.usda.gov/newgainapi/api/Report/DownloadReportByFileName?fileName=%27Pawsperity%27+in+the+Pet+Food+Market_Dubai_United+Arab+Emirates_TC2025-0006.pdf ; higher estimate and dog growth — https://www.happypet.tech/blog/growth-tips/dubai-pet-industry-overview
15. Basepaws pricing — https://knowyourdna.com/basepaws-reviews/ ; https://knowyourdna.com/dna-test-cats/
16. Saudi cat population estimates — https://www.indexbox.io/store/saudi-arabia-kw-cat-food-840-market-analysis-forecast-size-trends-and-insights/ ; https://www.indexbox.io/store/middle-east-kw-automatic-wet-cat-food-840-market-analysis-forecast-size-trends-and-insights/
17. Abu Dhabi pet registration — https://www.thenationalnews.com/news/uae/2026/02/01/law-demands-pet-owners-in-abu-dhabi-must-register-cats-and-dogs-by-february-3/
18. Dubai microchipping and registration — https://petsfirst.ae/en/blog/2026/07/pet-microchipping-in-dubai-the-complete-legal-guide-to-protecting-your/
19. Royal Canin UAE and Wisdom Panel — https://www.royalcanin.com/ae/about-us/our-partners/wisdom-panel
