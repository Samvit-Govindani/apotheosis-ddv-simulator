# apotheosis-ddv-simulator
Interactive 3D simulator of targeted drug delivery (DDVs) with immune evasion, extravasation, homing, and tumor impact. Educational toy model. Three.js + GSAP.
# Apotheosis 2.0 — Advanced Drug Delivery Vehicle (DDV) Simulator

Interactive 3D simulator that demonstrates core concepts in targeted nanomedicine:
vascular transport, extravasation into a leaky tumor microenvironment, active
targeting via ligands, immune evasion via stealth (PEG), and resulting tumor impact.

**Status:** Educational demo (deterministic enough for live presentations).  
**Tech:** Three.js (r128), GSAP, Tailwind CSS — all via CDN.

> ⚠️ Not for clinical or research decision-making. Models here are toy heuristics
> meant for teaching. See **License & Disclaimer**.

---

## Features

- **100 DDVs launched** into a stylized blood vessel network with a **leaky capillary loop** near the tumor.
- **Stealth vs. Targeting sliders:**  
  - PEG density → immune evasion probability  
  - Ligand count → binding probability & homing speed
- **Extravasation**: probabilistic while within the **leaky zone**.
- **Homing & Binding**: DDVs navigate toward the nearest tumor cell and attempt to bind.
- **Tumor response**: color/scale change on first hit (apoptotic), **fragmentation** on second hit.
- **Live Analysis**: DDVs active, tumor integrity, logs, post-mission debrief with efficacy score.
- **Zero build**: single HTML file; works on GitHub Pages.

---

## Run locally

Just open `index.html` in a modern browser (Chrome/Edge/Firefox). No server required.

> If your browser blocks local file textures/scripts, right-click and choose “Open With” → Chrome,
> or serve locally with `python -m http.server`.

---

## GitHub Pages

1. Create a repo (e.g., `apotheosis-ddv-simulator`).
2. Add `index.html`, `README.md`, and `LICENSE`.
3. Push, then enable **Settings → Pages → Deploy from branch → `main` / root**.

Your site will be live at `https://<your-username>.github.io/apotheosis-ddv-simulator/`.

---

## How it works (simplified)

- **Flow:** DDVs advance along +X through vessels; small sinusoidal offset simulates laminar perturbations.
- **Leaky zone:** Spherical region near the loop; while inside, DDVs have a baseline 5%/frame extravasation chance
  plus a ligand-based boost.
- **Homing speed:** `0.22–0.40` units/frame, scales with ligands.
- **Binding:** Distance < `0.9` + probability 35–85% depending on ligands.
- **Immune clearance:** Within 1.0 units of an immune cell, clearance chance inversely related to PEG density.
- **Efficacy score:** Combines tumor hits (+), immune evasion (+), and DDV expiry (toxicity, −).

---

## Educational prompts to try

- **High PEG, low ligands**: good evasion but poor binding (fewer tumor hits).  
- **Low PEG, high ligands**: binds better but immune system clears more DDVs.  
- **Medium on both**: typically best efficacy score in this toy model.

---

## License & Disclaimer

MIT License (see `LICENSE`).  
This is **not** a medical device, simulation, or validated model. For educational use only.
