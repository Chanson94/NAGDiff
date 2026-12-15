
### NAGDiff: Pixel-Space Diffusion with Null-Space Guidance and Adaptive Token Granularity for Image Super-Resolution

> [[Paper](https://arxiv.org/pdf/2612.12848)] &emsp; [[Supplemental Material](https://arxiv.org/pdf/2612.12848)] &emsp;![visitors](https://visitor-badge.laobi.icu/badge?page_id=Chanson94/NAGDiff)

> Hao Chen<sup>1,2</sup>, 
[Junyang Chen](https://jychen9811.github.io/)<sup>1,2</sup>, 
[Jinshan Pan](https://jspan.github.io/)<sup>1</sup>, 
[Xindong Zhang](https://scholar.google.com/citations?hl=zh-CN&user=q76RnqIAAAAJ&view_op=list_works&sortby=pubdate)<sup>2</sup>,
[Jiangxin Dong](https://scholar.google.com/citations?user=ruebFVEAAAAJ&hl=zh-CN&oi=ao)<sup>1</sup><br>
> <sup>1</sup> Nanjing University of Science and Technology, <sup>2</sup>OPPO Research Institute

> If NAGDiff is helpful for you, please help star the GitHub Repo. Thanks!

> Welcome to visit our website (专注底层视觉领域的信息服务平台) for low-level vision: [https://lowlevelcv.com/](https://lowlevelcv.com/)

---

<p align="center">
  <img width="800" src="./asserts/pipeline.png">
</p>

*Overview of NAGDiff. The two-step framework first reconstructs a faithful structural anchor and then performs null-space-guided detail refinement. ATG retains coarse tokens throughout the image and adds fine tokens to regions with high predicted reconstruction gains, with asymmetric attention controlling cross-stream interactions. NGFM approximately projects the re-noising perturbations onto the local Jacobian null space of a pretrained smoothing operator before the second flow update. The operator is pretrained separately and remains frozen during both training and inference of NAGDiff. During training, DMSD combines adversarial supervision from real HQ images for distribution alignment with semantic guidance from a frozen diffusion teacher. The lower branch illustrates the pretraining of the smoothing operator.
*

### 😊 You may also want to check our relevant works:

1. **FaithDiff (CVPR 2025)** [Paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_FaithDiff_Unleashing_Diffusion_Priors_for_Faithful_Image_Super-resolution_CVPR_2025_paper.pdf) | [Code](https://github.com/JyChen9811/FaithDiff)  
Unleashing diffusion priors with feature alignment and joint VAE–LDM optimization for faithful SR.

2. **CODSR (CVPR2026)** [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Bridging_Fidelity-Reality_with_Controllable_One-Step_Diffusion_for_Image_Super-Resolution_CVPR_2026_paper.pdf) | [Code](https://github.com/Chanson94/CODSR)  
   A one-step diffusion SR framework enabling region-discriminative activation of generative priors and precise semantic grounding.

3. **STCDiT (CVPR 2026)** [Paper](https://arxiv.org/abs/2511.18786) | [Code](https://github.com/JyChen9811/STCDiT)  

   A motion-aware VAE and anchor-frame-guided DiT framework enables stable video restoration, even under complex camera motions.

### 🚩 **New Features/Updates**

- ✅ December 14, 2026. Repository created.

### ⚡ **To do**
- Release the inference code.
- Release the training code.


### Citation

If this work is helpful for your research, please consider citing the following BibTeX entry.
```
@article{nagdiff,
  title={NAGDiff: Pixel-Space Diffusion with Null-Space Guidance and Adaptive Token Granularity for Image Super-Resolution},
  author={Chen, Hao and Chen, Junyang and Pan, Jinshan and Zhang, Xindong and Dong, Jiangxin},
  journal={arXiv preprint arXiv:2612.12848},
  year={2026}
}
```

### Contact
If you have any questions, please feel free to reach us out at <a href="mailto:csch@njust.edu.cn">csch@njust.edu.cn</a>.

