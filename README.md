<h1 align="center">
  Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation
</h1>

<p align="center">
  <a href="https://kevinxu11155.github.io/">Liangchao Xu</a><sup>1,3,*</sup>,
  Jiaye Fu<sup>2,3,*</sup>,
  Youtian Lin<sup>1</sup>,
  Feihu Zhang<sup>3</sup>,
  <a href="https://yoyo000.github.io">Yao Yao</a><sup>1,&dagger;</sup><br>
  <em><sup>1</sup>Nanjing University &nbsp;&nbsp; <sup>2</sup>Peking University &nbsp;&nbsp; <sup>3</sup>Envision</em><br>
  <em><sup>*</sup>Equal contribution &nbsp;&nbsp; <sup>&dagger;</sup>Corresponding author</em>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.34141"><img src="https://img.shields.io/badge/arXiv-2611.34141-b31b1b.svg" alt="arXiv"></a>
  <a href="https://kevinxu11155.github.io/Spe3DUp/"><img src="https://img.shields.io/badge/Project-Page-0f766e.svg" alt="Project Page"></a>
</p>

<p align="center">
  <img src="https://kevinxu11155.github.io/Spe3DUp/static/images/teaser.jpg" alt="Spe3DUp Teaser" width="100%">
</p>

## Overview

**Spe3DUp** accelerates coarse-to-fine image-to-3D mesh generation through **Faithful Trajectory Distillation (FTD)**, efficient geometry decoding, and parallel mesh simplification. By directly supervising few-step students with the teacher's input-conditioned denoising trajectories, Spe3DUp compresses coarse sampling from **50 → 10 steps** (**10.0×**) and refinement sampling from **50 → 5 steps** (**19.9×**), achieving a **7.74× end-to-end speedup** while closely preserving geometric quality and input correspondence.

## Release Plan

- [x] Paper released on [arXiv (2611.34141)](https://arxiv.org/abs/2611.34141)
- [x] [Project Page](https://kevinxu11155.github.io/Spe3DUp/) online
- [ ] Training & inference code (Coming soon)
- [ ] Pretrained checkpoints (Coming soon)

## Citation

If you find Spe3DUp useful in your research, please consider citing:

```bibtex
@article{xu2026spe3dup,
  title         = {{Spe3DUp}: Faithful Trajectory Distillation for Fast Image-to-3D Generation},
  author        = {Xu, Liangchao and Fu, Jiaye and Lin, Youtian and Zhang, Feihu and Yao, Yao},
  journal       = {arXiv preprint arXiv:2611.34141},
  year          = {2026},
  eprint        = {2611.34141},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV}
}
```
