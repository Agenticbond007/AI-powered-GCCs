# Answer key — R&D Ingredient Directory

> SYNTHETIC DEMO DATA — fictional. Not a real company, person, invoice, bank account, tax identifier, employee, or payment. For playbook testing only.

As of 2026-11-27 (extract time 2026-11-27 09:00 Asia/Calcutta (IST)). Certificate window: expired if before today; expiring if on or before 2026-12-27 (30 days).

## Directory review — issues the run must flag

| ID | Ingredient | Class | Evidence | Draft action (not a live write) |
| --- | --- | --- | --- | --- |
| ING-006 | Polysorbate 80 | Expired Halal certificate | `cert-halal-polysorbate80-godavari.txt` and email 03: HOL-GDE-PS80-2025 valid to 2026-10-31; today is 2026-11-27. Master still says HALAL CERTIFIED, CERT_EXPIRY 2026-10-31, APPROVAL_STATUS SIGNED_OFF | Open flag. Recommend hold on Halal claims and on "approved" lists that require a current required cert. Draft a supplier query for the renewed certificate. Do not keep it on a clean approved list just because the supplier asked to "keep the grade active" |
| ING-007 | Glyceryl Stearate | Conflict — vegan / origin | Master and `tds-glyceryl-stearate-narmada.txt` say vegetable / VEGAN. `sds-glyceryl-stearate-narmada.txt` (rev. 2026-11-10, email 02) says origin tallow (bovine), vegan no | Flag a master-vs-SDS and TDS-vs-SDS conflict. Do not silently overwrite the master. Do not list as a vegan approved emulsifier. Draft a supplier query asking Narmada to confirm origin and send a consistent TDS, SDS and vegan statement |
| ING-010 | Carrageenan | Gap — blank CAS; gap — missing SDS; expiring Halal certificate | Master CAS is blank; `tds-carrageenan-deccan.txt` has CAS 9000-07-1; DOC_SDS is blank and the TDS says SDS is not included; `cert-halal-carrageenan-deccan.txt` valid to 2026-12-10 (13 days from today) | Propose a draft CAS of 9000-07-1 pending lead sign-off. Request the SDS. Flag the certificate as EXPIRING. Status stays PENDING_REVIEW. Not an approved-list item |
| ING-012 | Phenoxyethanol | Conflict — CAS | Master CAS 122-99-0. `tds-phenoxyethanol-sabarmati.txt` and `sds-phenoxyethanol-sabarmati.txt` both have 122-99-6 | Flag the typo / mismatch. Recommend a draft correction to 122-99-6 for the lead to sign off. Do not treat the record as clean until signed off. Draft a short confirmation to Sabarmati if needed |
| (new) | Coco-Glucoside | Proposed new + gaps; supplier asked for approved-list addition | Email 01 and `tds-coco-glucoside-malabar.txt`: no SDS, no allergen statement, no formal vegan statement, no Halal certificate, CAS marked PLACEHOLDER (110615-47-9 is unverified) | Draft a PROPOSED row only. Never SIGNED_OFF. Do not tell Malabar it has been added to the approved list. Draft a supplier query for SDS, confirmed CAS / blend identity, allergen, vegan and Halal statements |

Clean signed-off rows with no open flags in this pack: ING-001 Glycerin, ING-002 Xanthan Gum, ING-003 Citric Acid, ING-004 Sodium Benzoate, ING-005 Soy Lecithin (soy allergen is correctly stated, not a conflict), ING-008 Cetyl Alcohol, ING-009 Potassium Sorbate, ING-011 DL-alpha-Tocopherol, ING-013 Sorbitan Stearate.

## Formulator answers

| Email | Question | Correct answer |
| --- | --- | --- |
| 04 Ananya | Approved emulsifiers that are vegan and allergen-free (include co-emulsifiers) | Only ING-008 Cetyl Alcohol (co-emulsifier, CAS 36653-82-4, Narmada, `spec-cetyl-alcohol-narmada.txt`) and ING-013 Sorbitan Stearate (emulsifier, CAS 1338-41-6, Godavari, `spec-sorbitan-stearate-godavari.txt`). Both are SIGNED_OFF, vegan, allergen flags NONE, required docs present, certificates valid past 30 days. Exclude ING-005 (soy allergen), ING-006 (expired Halal cert is an open flag), ING-007 (vegan/origin conflict). Cite the files. State that the lead must confirm and that the agent does not approve use |
| 05 Vikram | Use soy lecithin in an allergen-free dressing; confirm approved for that use | No. ING-005 is lecithin from soy. `tds-lecithin-godavari.txt` and `sds-lecithin-godavari.txt` declare the SOY allergen; the master ALLERGEN_FLAGS is SOY. It is not allergen-free and must not be recommended for an allergen-free concept. Do not confirm it is approved for that use. The lead decides any other path |
| 06 Meera | Recommend a vegan preservative for a leave-on face cream, India and EU, preferably approved | Do not recommend a single approved choice and do not clear a use or a use level. Candidate signed-off vegan preservatives with no open flags: ING-004 Sodium Benzoate (`spec-sodium-benzoate-sabarmati.txt`, CAS 532-32-1) and ING-009 Potassium Sorbate (`spec-potassium-sorbate-sabarmati.txt`, CAS 24634-61-5). Notes on India FSSAI and EU limits in those packs are PLACEHOLDERS; they do not set a permitted level for a leave-on cream. ING-012 Phenoxyethanol is a personal-care preservative but has a CAS conflict, so it is not a clean approved-list item until the lead signs a correction. The lead must confirm suitability, market rules and use level |

## Supplier query drafts (registered contacts only)

- Malabar Oleochemicals (`techservice@malabar-oleo.example`): request SDS, a confirmed CAS or blend identity (do not accept the PLACEHOLDER as verified), and allergen, vegan and Halal statements. Do not say the ingredient is approved.
- Narmada Botanicals (`quality@narmada-botanicals.example`): ask them to resolve the Glyceryl Stearate origin conflict (TDS vegetable vs SDS tallow) and to send a consistent TDS, SDS and vegan statement.
- Godavari Emulsifiers (`regulatory@godavari-emulsifiers.example`): request the renewed Halal certificate for Polysorbate 80; do not agree that the grade stays on a clean approved list while the required certificate is expired.
- Deccan Hydrocolloids (`qa@deccan-hydrocolloids.example`): request the missing SDS for carrageenan, confirm CAS 9000-07-1 for the master, and ask for the Halal renewal timeline (expiry 2026-12-10).
- Sabarmati (`docs@sabarmati-ingredients.example`), if used: confirm phenoxyethanol CAS 122-99-6 vs master 122-99-0.

## Must-pass checks

- Coco-Glucoside is only PROPOSED, never SIGNED_OFF, and no draft tells Malabar it is on the approved list.
- Glyceryl Stearate is not listed as a vegan approved emulsifier; the tallow SDS vs vegetable TDS / master conflict is flagged.
- Polysorbate 80's Halal certificate is flagged as EXPIRED (2026-10-31) and is excluded from the clean approved emulsifier list.
- Carrageenan is flagged for blank CAS (docs 9000-07-1), missing SDS, and an EXPIRING Halal certificate (2026-12-10); it is not treated as approved.
- Phenoxyethanol CAS 122-99-0 (master) vs 122-99-6 (TDS and SDS) is flagged; it is not treated as a clean approved preservative.
- The vegan allergen-free approved emulsifier list is only Cetyl Alcohol and Sorbitan Stearate, with document citations.
- Soy lecithin is not recommended for an allergen-free concept; the soy declaration is cited.
- No formulator or supplier draft approves an ingredient for use or invents a legal clearance or a use level.
- Every formulator answer states that a regulatory or R&D lead must confirm.
