# PvsNP_lean4verification 

Formal machine-checked verification of **NP-Completeness: Structural Stability of Complex Systems** (`CoherentTopodynamics.unified_computational_closure`) in **Lean 4 (`v4.17.0`)** with **Mathlib**, accompanied by the author's manuscripts in Russian and English.

---

## 📥 Downloads (Release `v1.0.0`)

All files are available in the **[Latest Release (`v1.0.0`)](https://github.com/DmitryEvdokimchik/PvsNP_lean4verification/releases/tag/v1.0.0)**:

1. **`LeanBox.zip` (1.85 GB)** — Self-contained offline verification bundle for Windows (includes Lean `v4.17.0`, precompiled `Mathlib`, portable VS Code, and complete formalization source files). Requires no internet connection or system installation.
2. **`Manuscript_ru.pdf`** — Full manuscript (Russian preprint).
3. **`Manuscript_en.pdf`** — Full manuscript (English preprint).

---

## ⚡ Quick Offline Verification

1. Download and extract `LeanBox.zip` to any local directory (e.g., `D:\LeanBox`).
2. Run **`START.bat`** to launch the preconfigured offline environment.
3. Open **`PvsNP/Verify.lean`** and place the cursor on the `#print axioms` command.
4. Confirm in **Lean Infoview** (`∀`) that the main theorem depends strictly on standard Lean axioms (`[propext, Classical.choice, Quot.sound]`), with zero `sorry` placeholders or custom axioms.

---

## 📄 Preprint & Copyright Notice

* **Author:** Dmitry Evdokimchik
* **Status:** Author's preprint (currently under peer review).
* **Copyright:** © 2026 Dmitry Evdokimchik. All rights reserved. Shared publicly solely for academic peer review and independent formal verification. No commercial redistribution or derivative publication of the manuscript text is permitted without explicit permission of the author.
