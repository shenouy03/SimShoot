<div align="center">

<a href="https://shenouy03.github.io/simshoot/#gh-light-mode-only">
  <img alt="SimShoot" src="assets/simshoot-logo-light.svg#gh-light-mode-only" height="84">
</a>
<a href="https://shenouy03.github.io/simshoot/#gh-dark-mode-only">
  <img alt="SimShoot" src="assets/simshoot-logo-dark.svg#gh-dark-mode-only" height="84">
</a>

<h2>Edit the Shoot, Not the Shot:<br>Aesthetic Portrait Reshooting with Video Action Simulators</h2>

<p>
  <a href="https://shenouy03.github.io/simshoot/"><img src="https://img.shields.io/badge/Project_Page-SimShoot-2862c9?style=flat-square" alt="Project Page"></a>
  <a href="https://shenouy03.github.io/simshoot/#sec-video"><img src="https://img.shields.io/badge/Demo_Video-Watch-0a7c63?style=flat-square" alt="Demo Video"></a>
  <a href="https://www.youtube.com/watch?v=I_-DnAUxps8"><img src="https://img.shields.io/badge/YouTube-Demo_Video_(4K)-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="Demo Video on YouTube"></a>
  <a href="https://arxiv.org/abs/2611.37825"><img src="https://img.shields.io/badge/arXiv-2611.37825-b31b1b?style=flat-square" alt="arXiv 2611.37825"></a>
  <a href="https://huggingface.co/papers/2611.37825"><img src="https://img.shields.io/badge/HF_Paper-2611.37825-ffd21e?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Paper"></a>
  <img src="https://img.shields.io/badge/Code_%26_Models-Coming_Soon-49525e?style=flat-square" alt="Code and Models Coming Soon">
</p>

</div>

> **📢 Notice:** Source code, pretrained Action LoRA weights, and dataset construction pipelines **will be released soon**. In the meantime, watch our **[demonstration video on YouTube](https://www.youtube.com/watch?v=I_-DnAUxps8)**, and explore interactive multi-round walkthroughs and ablation comparisons on the **[Project Page](https://shenouy03.github.io/simshoot/)**.

---

## Abstract

**Aesthetic portrait reshooting** aims to improve portrait aesthetics through adjustments available during a photoshoot, including camera control, pose, expression, and lighting. Existing image editors can produce visually appealing outputs without faithfully realizing requested photographic changes, while their single-image outputs make the extent of each adjustment difficult to control.

We propose **SimShoot**, which couples a vision-language planner and selector with a video diffusion model adapted as a photographic action simulator. For each proposed adjustment, the simulator generates a gradual visual transition from the current portrait, exposing intermediate outcomes across execution extents as the action unfolds over successive video frames. The selector chooses an appropriate frame, and the selected portrait together with visual feedback guides subsequent planning in a closed loop.

To specialize the simulator for faithful and isolated action execution, we construct single-action training videos through rendered 3D camera trajectories (**BlenderSynth**), endpoint-conditioned portrait generation (**RealSynth**), and linear-light relighting synthesis. Across both open-ended and targeted reshooting on our 240-portrait **AesReShot-Eval** benchmark, SimShoot surpasses reshooting and open-weight editing baselines on portrait-specific aesthetic metrics and in crowd-sourced human preference. It matches the proprietary Nano Banana 2.1 in overall human preference while surpassing it across all six automatic aesthetic metrics in targeted reshooting, and achieves the highest instruction completion under multi-VLM judges while human raters judge its completion comparable to the strongest editors.

---

## Method Overview

<p align="center">
  <img src="assets/simshoot-workflow.png" alt="SimShoot Closed-Loop Workflow" width="96%">
</p>

Instead of editing a portrait in a single opaque pass, **SimShoot** separates *which* photographic action to take from *how far* to execute it across an iterative closed loop:

- **VLM Planner**: Proposes one structured DSL photographic action $a_t$ at a time (closed-set Camera & Lighting, or open-vocabulary Pose & Expression) conditioned on initial portrait $I_0$, current portrait $I_t$, optional user goal $u$, and cross-round visual feedback.
- **VDM Action Simulator**: Specializes a frozen video diffusion backbone (MiniMax H3) with **7 single-action LoRA adapters** (`cam_orbit`, `cam_translate`, `cam_zoom`, `cam_dof`, `pose`, `expression`, `light`) to roll out each command into a smooth continuous transition.
- **Coarse-to-Fine Selector**: Inspects 5 evenly spaced candidate frames starting from unchanged $I_t$, and optionally refines promising local intervals at **zero extra video generation cost** to choose $I_{t+1}$—or rejects and retains $I_t$.

---

## Dataset Crafting & Action LoRA Training

<p align="center">
  <img src="assets/simshoot-dataset.png" alt="SimShoot Dataset Construction Overview" width="96%">
</p>

To teach faithful photographic execution and action isolation, we construct **1,258 verified single-action training clips** (plus 142 validation and 133 test clips) across **65 DSL primitives (98 parameterized variants)** via three complementary routes:

1. **BlenderSynth**: Physically accurate Cycles camera orbit, translation, and zoom trajectories across 20 rigid objects and 10 scenes with geometric & VLM preview checks.
2. **RealSynth**: Verified PortraitCraft pose/expression endpoint pairs and RealBokeh optical aperture pairs converted into smooth transitions via first-and-last-frame conditioning.
3. **Linear-Light Synthesis**: Verified relit portrait pairs blended in linear-light RGB with smooth temporal schedules, paired with **progress-aware temporal sampling** across visual change.

---

## Release Roadmap

- [x] Interactive Project Page & Demonstration Video ([shenouy03.github.io/simshoot](https://shenouy03.github.io/simshoot/))
- [x] Demonstration Video on YouTube ([youtu.be/I_-DnAUxps8](https://www.youtube.com/watch?v=I_-DnAUxps8))
- [x] Preprint on arXiv ([arXiv:2611.37825](https://arxiv.org/abs/2611.37825))
- [ ] Closed-Loop Reshooting Inference Code (`Planner` + `Action Simulator` + `Selector`)
- [ ] Pretrained Weights for All 7 Single-Action LoRA Adapters
- [ ] Single-Action Simulator Training & Progress-Aware Sampling Scripts
- [ ] Evaluation Benchmark & Scoring Suite

---

## Citation

If you find **SimShoot** useful in your research, please consider citing our work:

```bibtex
@article{ouyang2026simshoot,
  title     = {Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators},
  author    = {Ou-Yang, Shen and Chen, Dong and Lin, Xianhui and Li, Xiaoming},
  journal   = {arXiv preprint arXiv:2611.37825},
  year      = {2026}
}
```
