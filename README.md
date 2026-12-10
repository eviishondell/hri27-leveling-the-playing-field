# Leveling the Playing Field: Enabling Adults with Motor Limitations to Participate in Play via Mobile Manipulator Robots (HRI '27)

**Authors:** Evolone Layne\*, Yaxuan Mao\*, Ege Caglar, Maya Cakmak  
**Affiliation:** Paul G. Allen School of Computer Science & Engineering, University of Washington  
**Venue:** ACM/IEEE International Conference on Human-Robot Interaction (HRI '27), March 8–12, 2027, Santa Clara, CA  
*\*Equal contribution*

---

## Overview

This repository hosts the supplementary methodological artifacts for our HRI '27 paper investigating how adults with severe motor limitations ($N=3$) experience physical recreation through a teleoperated mobile manipulator (Hello Robot Stretch RE3) and how task framing, pacing, social context, and physical consequences shape desired control and error tolerance.

### Repository Structure

* `README.md` — Project overview, citation, and artifact index
* `vignettes/`
  * `prompts.md` — Generation procedure, standardization rules, and Google Veo prompts
  * `videos/` — Six matched AI-generated video failure probes (MP4)
* `qualitative-coding/`
  * `qualitative_codebook.md` — Thematic codebook, definitions, and verbatim participant excerpts
  * `qualitative_codebook.pdf` — Archival PDF version submitted to ACM Digital Library

---

## 1. Phase 3 Task-Framing Video Vignettes (`vignettes/`)

To probe failure attribution, affective penalties, and control allocation consistently across recreational and functional tasks without imposing repetitive physical breakdowns *in situ*, we generated six matched video vignettes using **Google Veo** (image-to-video generation from staged reference photographs of a power-wheelchair user with an AAC device alongside a Stretch RE3 mobile manipulator).

* **Generation Protocol & Prompts:** See [`vignettes/prompts.md`](vignettes/prompts.md) for the exact standardization constraints (static medium-wide framing, constant indoor tabletop setting, neutral lighting, no cuts or text overlays), Phase 3 accessible slide presentation protocol, and verbatim prompt text.
* **Matched Task Pairs (`vignettes/videos/`):**
  1. **Gross Ballistic Manipulation:** Basketball hoop shot failure vs. tabletop litter disposal failure.
  2. **Fine Motor Ingress:** Playing card draw/slotting drop vs. mail envelope sorting drop.
  3. **Planar Surface Contact:** Shuffleboard puck overshoot vs. shared dining plate pass trajectory error.

---

## 2. Qualitative Codebook & Analytical Scope (`qualitative-coding/`)

Across Phases 1–3, we collected approximately **9 hours** of video and audio recordings (~3 hours each from Phase 1 exploratory play, Phase 2 adapted mini-golf deployment, and Phase 3 in-home contextual inquiry interviews). Phases 1–2 ($\approx 6$ hours) were analyzed inductively via video review and field notes to inform the Phase 3 matched task probes, while Phase 3 ($\approx 3$ hours) was transcribed verbatim (including AAC selections and non-verbal confirmations) and coded via affinity diagramming into seven thematic categories.

* **Codebook Documents:** See [`qualitative-coding/qualitative_codebook.md`](qualitative-coding/qualitative_codebook.md) or download [`qualitative-coding/qualitative_codebook.pdf`](qualitative-coding/qualitative_codebook.pdf) for operational definitions, sub-codes, and de-identified participant excerpts across **P1–P3**.

---

## Citation

```bibtex
@inproceedings{layne2027leveling,
  author    = {Layne, Evolone and Mao, Yaxuan and Caglar, Ege and Cakmak, Maya},
  title     = {Leveling the Playing Field: Enabling Adults with Motor Limitations to Participate in Play via Mobile Manipulator Robots},
  booktitle = {Proceedings of the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27)},
  year      = {2027},
  location  = {Santa Clara, CA, USA},
  publisher = {ACM}
}
```
