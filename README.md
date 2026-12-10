# Leveling the Playing Field: Video Vignettes & Generation Prompts (HRI '27)

Supplementary materials for the ACM/IEEE HRI '27 paper:

> **Leveling the Playing Field: Enabling Adults with Motor Limitations to Participate in Play via Mobile Manipulator Robots**  
> Evolone Layne, Yaxuan Mao, Ege Caglar, and Maya Cakmak  
> Paul G. Allen School of Computer Science & Engineering, University of Washington

## Overview
This repository contains the six paired, AI-generated video vignettes and standardized text prompts used during Phase 3 contextual inquiry interviews to probe failure attribution, error tolerance, and control allocation preferences across matched recreational and functional tasks.

## Generation Methodology
- **Model:** Google Veo (image-to-video conditioning)
- **Conditioning:** Staged reference photographs depicting a power-wheelchair operator using an AAC communication device alongside a Hello Robot Stretch mobile manipulator in an indoor tabletop research setting.
- **Standardization:** Across each matched task pair, prompts held camera framing (static medium-wide side view), indoor lighting, operator posture, and robot kinematics constant while isolating task framing (recreational vs. functional) and mechanical failure modes (grasp slips or planar trajectory/stopping errors).

## Repository Contents

### `/videos`
| Pair | Kinematic Profile | Recreational Vignette | Functional Analogue | Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Gross Ballistic Manipulation | `01_basketball_grasp_fail.mp4` | `02_litter_grasp_fail.mp4` | Repeated unsuccessful pickup/grasp attempts |
| **2** | Fine Motor Ingress | `03_card_slotting_fail.mp4` | `04_mail_sorting_fail.mp4` | Grasp slip / failed planar insertion |
| **3** | Planar Surface Contact | `05_shuffleboard_overshoot.mp4` | `06_plate_pass_miss.mp4` | Stopping overshoot / off-axis slide |

### `/prompts`
- `prompts.md` — Full verbatim image-to-video prompts used to generate each vignette.

## Citation
```bibtex
@inproceedings{layne2027leveling,
  title     = {Leveling the Playing Field: Enabling Adults with Motor Limitations to Participate in Play via Mobile Manipulator Robots},
  author    = {Layne, Evolone and Mao, Yaxuan and Caglar, Ege and Cakmak, Maya},
  booktitle = {Proceedings of the 2027 ACM/IEEE International Conference on Human-Robot Interaction (HRI '27)},
  year      = {2027},
  publisher = {ACM}
}
