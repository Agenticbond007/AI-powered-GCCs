# R&D Ingredient Directory — Agent Playbook

Status: v1, free agent kit. Review with your regulatory / R&D lead before live use.
Use: GCC R&D and formulation teams in food and personal care in India, maintaining an ingredient master. Generic template.
Scope: Read supplier spec sheets, TDS/SDS summaries and emails, maintain a draft ingredient directory, flag gaps, conflicts and expiring certificates, draft supplier queries, and answer formulator questions with citations. Never approve an ingredient for use. A named regulatory or R&D lead signs off every master change and every use decision.

## 1. Inputs

- Supplier emails and formulator emails to the R&D ingredients mailbox.
- `ingredient_master.csv` — the current directory (name, INCI / common name, CAS, function, supplier, grade, allergen flags, vegan / Halal status, India FSSAI or BIS and EU regulatory notes as placeholders, shelf life, storage, cost band, document links, last-verified date, approval status).
- `supplier_master.csv` — registered supplier contacts.
- `directory_policy.csv` — required documents, certificate window, conflict and approval rules.
- `demo-data/documents/` — TDS, SDS summaries, spec packs and certificates.

Use the extract time (2026-11-27 09:00 Asia/Calcutta (IST) in the demo) as "today". Regulatory notes are placeholders, not legal determinations.

## 2. Hard controls

1. Draft only. A named regulatory or R&D lead approves every master-data change and every "approved for use" decision. The agent never writes the live master.
2. Never tell a formulator or supplier that an ingredient is approved, cleared, or added to the approved list.
3. Never approve an ingredient for use in a formula, market or concept.
4. Do not silently overwrite the master when a document disagrees with it. Flag the conflict and cite both sources.
5. When listing "approved" ingredients for a query, include only SIGNED_OFF rows that match the filters and have no open flags (conflicts, expired or expiring required certificates, missing required documents or required fields).
6. Do not invent a CAS, allergen status, vegan or Halal claim, or a legal clearance. If a CAS is marked PLACEHOLDER or is uncertain, say so.
7. Quote only figures and dates that appear in the files. Show the working for certificate windows (expired vs expiring within 30 days).

## 3. Procedure

1. Read the policy, the master, the supplier list and every document. Index each ingredient to its source files.
2. Compare the master to the documents. Flag gaps (blank required fields, missing TDS or SDS, missing Halal certificate where status is Certified) and conflicts (CAS, allergen, vegan, Halal or origin disagreements, including document-to-document).
3. Check every certificate date against today. EXPIRED if the date is before today; EXPIRING if it falls within 30 days.
4. For a new ingredient not on the master, draft a proposed row with status PROPOSED and list the gaps. Do not mark it SIGNED_OFF.
5. Draft supplier queries for missing documents, expired or expiring certificates, and conflicts that need a supplier confirmation (registered contact only).
6. Answer each formulator question from the directory and the documents, with citations (file name and the field used). Apply the approved-list rule. End every answer with a statement that the lead must confirm and that the agent does not approve use.
7. Write the directory review log and the approval list.

## 4. Outputs

- `ingredient_directory_review.csv`: ingredient, issue class (gap / conflict / expired cert / expiring cert / proposed new / clean), fields involved, evidence (file + extract), recommended draft action, approver.
- Formulator answer drafts, each with citations and the no-approval statement.
- Supplier query drafts for missing documents, certificate renewals and conflict confirmations.
- A tracker of items that need human approval (every master change and every use decision).

## 5. Escalation

Any request to add an ingredient to the approved list, any use-clearance question, vegan or allergen conflicts, expired certificates, uncertain CAS values, and any regulatory interpretation beyond the placeholder notes → regulatory / R&D lead, same day.
