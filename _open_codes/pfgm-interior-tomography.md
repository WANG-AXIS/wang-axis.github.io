---
title: "PFGM_Interior_Tomography"
full_title: "FORCE-Interior: Measurement-Consistent Adaptation of a Poisson-Flow Generative Prior for Interior CT"
summary: "A training-free method that reuses a pretrained Poisson-flow generative CT prior for interior tomography, keeping the reconstruction consistent with the truncated measurements at every sampling step."

area: CT Imaging and Reconstruction
year: 2026
date: 2026-07-15
venue: "arXiv preprint"
venue_detail: "arXiv:2607.14320 (2026)"
authors:
  - Kang Chen
  - Wenjun Xia
  - Jianxu Wang
  - Mahmud Wasif Nafee
  - Ge Wang

thumbnail: pfgm-interior-tomography.png
figure_caption: "The FORCE-Interior pipeline: the truncated sinogram gives a full-FOV warm start, which is perturbed and then refined by a frozen PFGM++ prior with data-consistency conditioning at each of 50 sampling steps."

code: https://github.com/WANG-AXIS/PFGM_Interior_Tomography
code_status: released
code_scope: "Inference and data-preparation code; pretrained PFGM++ prior on Hugging Face"
framework: "PyTorch, TIGRE"

arxiv: https://arxiv.org/abs/2607.14320
links:
  - label: "Pretrained prior (Hugging Face)"
    url: https://huggingface.co/Peteroos/FORCE-Interior

tags:
  - "Interior tomography"
  - "Poisson flow generative model"
  - "Training-free"

bibtex: |
  @article{chen2026forceinterior,
    title   = {FORCE-Interior: Measurement-Consistent Adaptation of a Poisson-Flow Generative Prior for Interior CT},
    author  = {Chen, Kang and Xia, Wenjun and Wang, Jianxu and Nafee, Mahmud Wasif and Wang, Ge},
    journal = {arXiv preprint arXiv:2607.14320},
    year    = {2026}
  }
---

Interior tomography reconstructs a region of interest (ROI) from projections truncated to the rays that pass through it. The problem is ill-posed, and existing deep-learning methods can be sensitive to changes in ROI geometry and noise. FORCE-Interior is a training-free method that adapts a pretrained Poisson-flow generative CT prior (PFGM++) to interior CT, so nothing is retrained for the interior task.

The method first reconstructs the full field of view from the truncated sinogram with OS-SART, instead of the ROI alone, and uses this as a warm start. The frozen prior then refines it, and truncation-mask-aware OS-SART updates re-impose the measured rays at every sampling step to keep the result consistent with the data. In the experiments, FORCE-Interior achieves the best PSNR, SSIM and LPIPS at the two more severely truncated synthetic ROI sizes and is competitive at the largest one, while keeping projection-domain residuals low. The results support measurement-consistent reuse of a generative CT prior; clinical and patient-level validation is still needed.

## What's in the repository

- Inference code for FORCE-Interior, with the paper's settings in a single configuration file
- Scripts that convert Mayo DICOM data and simulate interior scans with truncated sinograms and full-FOV warm starts
- The dataloader used to train the prior, and a link to the pretrained PFGM++ weights on Hugging Face
