# PVS Formalization of Baer Rings

This repository contains the complete PVS formalization accompanying the paper 
"Formalization of Baer rings in PVS".

## How to Verify
1. Open PVS (Prototype Verification System).
2. Load the file `baer_ring_lemmas.pvs`.
3. Typecheck all theories using `M-x tcp`.
4. All proofs should be verified without errors.

## Repository Structure
- `idempotent_def.pvs` / `.prf` – Idempotent elements
- `nilpotent_def.pvs` / `.prf` – Nilpotent elements
- `special_subrings.pvs` / `.prf` – Annihilators, corners, center
- `baer_ring_def.pvs` / `.prf` – Baer, Rickart, quasi-Baer, p.q.-Baer definitions
- `baer_ring_lemmas.pvs` / `.prf` – Theorems and lemmas

## Contact
[Your Email]