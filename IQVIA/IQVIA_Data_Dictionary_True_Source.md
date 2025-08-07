# IQVIA Data Dictionary – Updated Categorical Fields (True Source)

## NFC1
**Description:** New Formulation Code – Describes dosage form and release type.

- `A ORAL SOLID ORDINARY`: Standard oral solids (e.g., tablets, capsules)
- `B ORAL SOLID RETARD`: Oral solids with sustained/retard release
- `D ORAL LIQUID ORDINARY`: Syrups, oral drops, standard liquids
- `E ORAL LIQUID RETARD`: Oral liquids with extended/sustained release
- `F PARENTERAL ORDINARY`: Standard injectables (solutions, suspensions)
- `G PARENTERAL RETARD`: Injectables with modified/sustained action
- `H RECTAL SYSTEMIC`: Suppositories for systemic effect
- `I NASAL SYSTEMIC`: Nasal sprays intended for systemic absorption
- `J OTHER SYSTEMIC`: Systemic drugs via uncommon routes (e.g., implants)
- `K ORAL TOPICAL`: Oral treatments acting topically (e.g., mouthwashes)
- `M TOPICAL DERMATOLOGICAL, HAEMORRHOIDAL, EXTERNAL`: Creams, ointments for skin, external use
- `N OPHTHALMIC`: Eye drops, gels
- `P OTIC`: Ear drops
- `Q NASAL TOPICAL`: Nasal sprays with local action (e.g., decongestants)
- `R LUNG ADMINISTRATION`: Inhalation drugs (e.g., for asthma, COPD)
- `T VAGINAL`: Pessaries, vaginal creams/tablets
- `V NON-HUMAN USE AND OTHERS`: Animal health products or unclassified routes

## OTC Group
**Description:** Over-the-counter therapeutic grouping, based on IQVIA's commercial/clinical classification.

**Examples:**
- `NTR`: Nutrition-related therapies
- `OTC`: Over-the-counter medications
- `PAC`: Pain and Cold (general)
- `PEC`: Pain and Cold (children)
- `RX`: Prescription-only products

## Pharma and OTC
**Description:** Indicates product's regulatory-commercial class (e.g., PHARMA vs CHC, Rx vs OTC, registered vs non-registered).

**Examples:**
- `CHC - NON-REG`: Consumer Healthcare – Not registered
- `PHARMA - CHC (REG)`: Pharmaceutical Consumer Health – Registered
- `PHARMA - RX`: Pharmaceutical – Prescription

## OTC 1
**Description:** High-level OTC classification based on therapeutic use.

**Examples:**
- `01 COUGH COLD AND OTHER RESPIRATORY PRODUCTS`: Respiratory treatments
- `02 PAIN RELIEF`: Pain medications
- `03 DIGESTIVE AND OTHER INTESTINAL PRODUCTS`: GI medications
- `04 VITAMINS, MINERALS AND NUTRITIONAL SUPPLEMENTS`: Nutritional supplements
- `05 TONICS AND OTHER STIMULANTS`: General tonics, energy boosters

## EPHMRA ATC 1
**Description:** EphMRA ATC level 1 classification – high-level therapeutic class.

**Examples:**
- `A ALIMENTARY TRACT,METABOL`: Gastrointestinal and metabolic treatments
- `B BLOOD + B.FORMING ORGANS`: Hematology-related drugs
- `C CARDIOVASCULAR SYSTEM`: Heart and blood pressure treatments
- `D DERMATOLOGICALS`: Skin treatments
- `G G.U.SYSTEM & SEX HORMONS`: Genito-urinary and hormonal therapies

## Prescription Status
**Description:** Detailed classification of product availability by regulatory status.

**Examples:**
- `BR - OVER THE COUNTER MEDICINE`: Can be sold without prescription
- `R - PRESCRIPTION ONLY MEDICINE`: Requires prescription
- `NR - PRESCRIPTION ONLY MEDICINE, IN TWO COPIES FOR REIMBURSEMENT`: Rx drug, dual-copy prescription for insurance claim
- `SZ - TO BE USED ONLY IN STATIONARY HEALTHCARE INSTITUTIONS`: Only for in-hospital use
- `SZN - TO BE USED ONLY IN STATIONARY HEALTHCARE - NON-REIMBURSED`: In-hospital use, not reimbursed

