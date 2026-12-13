# RTP: Recall Then Prune for the Recall–Interference Paradox in High-Resolution MLLMs

**AAAI 2027 · Extended Version**

Enzhao Li<sup>1,∗</sup>, Xing Wang<sup>2,∗</sup>, Yan Kou<sup>2</sup>, Zongben Xu<sup>1,†</sup>

<sup>1</sup> School of Mathematics and Statistics, Xi'an Jiaotong University  
<sup>2</sup> School of Computer Science and Technology, Faculty of Electronic and Information Engineering, Xi'an Jiaotong University

<sup>∗</sup> These authors are co-first authors. <sup>†</sup> Corresponding author.

**[Download the extended paper (PDF, 22 pages)](https://github.com/enlumia/RTP-Extended/raw/refs/heads/main/RTP_Extended.pdf)** · [View PDF](RTP_Extended.pdf) · [Code](https://github.com/enlumia/RTP) · [Supplementary files](#supplementary-files)

## Extended version

This paper was accepted at the 41st AAAI Conference on Artificial Intelligence (AAAI-27). The extended version includes the technical appendices (pp. 11–22), with implementation details, additional experiments, statistical analyses, and proofs.

## Abstract

Fine-grained reasoning in high-resolution images requires multimodal large language models (MLLMs) to locate small, question-relevant regions without overwhelming the final decoder. When a single relevance threshold controls both region discovery and crop selection, recovering more evidence also admits additional visual content. Threshold sweeps and fixed-evidence experiments reveal a recall–interference trade-off: restrictive selection can miss relevant regions, whereas permissive selection can introduce redundant or irrelevant crops that reduce answer accuracy. We call this the recall–interference paradox and propose RTP (Recall Then Prune), a training-free two-stage method for frozen white-box MLLMs. Hidden-State-Assisted Recall (HSAR) combines purified role-conditioned attention with multi-layer hidden-state similarity to recover regions missed by attention alone. Posterior-Sufficient Pruning (PSP) scores each crop in isolation and selects the smallest subset satisfying a joint evidence criterion under a finite-witness model. In our evaluation, RTP improves overall accuracy over HiDe in all nine backbone–benchmark settings on V\* and HR-Bench at 4K/8K, and fixed presets transfer to the evaluated multiple-choice subsets of ZoomBench and TreeBench. With Qwen3-VL-8B, RTP reaches 95.3% on V\*, 82.8% on HR-Bench-4K, and 81.5% on HR-Bench-8K, improving direct answering by 12.0, 5.6, and 8.9 percentage points, respectively. On V\*, PSP removes 45.9%–70.0% of HSAR crops before final decoding. Fixed-evidence interventions further show that pruning recovers accuracy even when the target crops are already available.

## Supplementary files

| Paper section | File | Contents |
| --- | --- | --- |
| Appendix A.5 | [Role extraction](prompts/locator_prompt.txt) | Full prompt with examples and output instructions |
| Appendix C.3 | [Adaptive crop counts](data/psp_adaptive_packet_summary.csv) | Minimum, maximum, and mean number of crops selected in nine settings |
| Appendix C.3 | [Selector comparison](data/psp_official_category_counts.csv) | Group sizes and correct predictions for Full PSP, Top-1, Top-2, and thresholding across 28 groups |
| Appendix D | [V\* evaluation subset](data/vstar_injection_ids.csv) | Question IDs, categories, image filenames, and target counts for the 169 questions used in the crop injection experiments |
| Table A11 | [Random crop injection](data/random_crop_seed_accuracy.csv) | Accuracy for each seed with one to eight additional crops |
| Table A12 | [Fixed-geometry controls](data/pixel_control_seed_accuracy.csv) | Accuracy for each seed under the real, blank, patch-shuffled, and donor conditions |

In the two accuracy files, each column name pairs a seed with `_all` (all crops) or `_psp` (after pruning). Values are percentages. The selector comparison reports counts. To reproduce the category-balanced accuracy, divide each count by the group size `n` and average the 28 group accuracies with equal weight.

## Code and citation

The [official implementation](https://github.com/enlumia/RTP) contains the inference and evaluation code. If you use this work, please cite the AAAI-27 conference paper.

> Enzhao Li, Xing Wang, Yan Kou, and Zongben Xu. *RTP: Recall Then Prune for the Recall–Interference Paradox in High-Resolution MLLMs*. AAAI 2027.

## Copyright and permissions

This repository contains the authors’ extended manuscript of the paper accepted at AAAI-27, including technical appendices and additional experimental results.

**Conference paper**

Copyright © 2027, Association for the Advancement of Artificial Intelligence ([www.aaai.org](https://aaai.org/)). All rights reserved.

For questions about material exclusive to this extended version, please contact [Enzhao Li](mailto:ezli@stu.xjtu.edu.cn).
