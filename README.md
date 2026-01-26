# STAR: Semantic Table Representation with Header-Aware Clustering and Adaptive Weighted Fusion for Table Retrieval

<p align="center">
  <a href="https://doi.org/10.1145/3774904.3792962"><img src="https://img.shields.io/badge/WWW%202026-Paper-blue" alt="Paper"></a>
  <a href="#"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg" alt="License"></a>
  <a href="https://pytorch.org/"><img src="https://img.shields.io/badge/PyTorch-2.0+-ee4c2c?logo=pytorch&logoColor=white" alt="PyTorch"></a>
  <a href="https://huggingface.co/BAAI/bge-m3"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-BGE--M3-orange" alt="HuggingFace"></a>
</p>

<p align="center">
  <b>Shui-Hsiang Hsu</b>, <b>Tsung-Hsiang Chou</b>, <b>Chen-Jui Yu</b>, <b>Yao-Chung Fan</b>
  <br>
  National Chung Hsing University, Taiwan
</p>

---

## Overview

**STAR (Semantic Table Representation)** is a lightweight framework for table retrieval that improves semantic alignment between natural language queries and structured tables.

Unlike prior methods that rely on heuristic row sampling and simple concatenation, STAR enhances table representations through:

1. **Header-Aware Semantic Clustering**  
   - Applies K-means clustering with header-aware embeddings  
   - Selects representative rows to construct diverse partial tables

2. **Clustering-Guided Query Generation**  
   - Generates cluster-specific synthetic queries using LLMs  
   - Covers diverse semantic aspects of large tables

3. **Adaptive Weighted Fusion**  
   - Separately encodes tables and synthetic queries  
   - Integrates representations via fixed or dynamic weighting strategies

<p align="center">
  <img src="figures/star_framework.png" width="90%" alt="STAR Framework">
</p>

---

> [!IMPORTANT]
> **🚧 Code Coming Soon**
>
> We are currently preparing the source code for public release.  
> The complete implementation will be available shortly.
>
> **TODO:**
> - [ ] Header-aware K-means clustering
> - [ ] Clustering-guided query generation pipeline
> - [ ] Fixed / Dynamic weighted fusion modules
> - [ ] Retrieval and evaluation scripts
> - [ ] Pre-trained table embeddings

---

## Key Results

STAR consistently outperforms **QGpT** across five public benchmarks, demonstrating the effectiveness of semantic clustering and weighted fusion.

**Average performance gains (DWF):**
- **+6.39 pp** R@1
- **+6.06 pp** R@5

| Method | Mimo (CH) | Mimo (EN) | OTTQA | FetaQA | E2E-WTQ | Avg. R@1 |
|------|:---------:|:---------:|:-----:|:------:|:-------:|:--------:|
| QGpT | 49.81 | 50.66 | 51.45 | 33.95 | 41.49 | 45.47 |
| **STAR (DWF)** | **51.58** | **58.89** | **54.07** | **36.25** | **58.51** | **51.86** |

---

## Datasets

We evaluate STAR on five widely used table retrieval benchmarks:

- **MimoTable (CH / EN)** – Real-world Excel-style tables
- **OTTQA** – Open-domain table QA
- **FetaQA** – Free-form table QA
- **E2E-WTQ** – End-to-end WikiTableQuestions

---

## Method Highlights

- **Encoder-Agnostic**: STAR does not modify retriever architectures  
- **Schema-Aware**: Incorporates header semantics during clustering  
- **Flexible Fusion**: Supports both fixed and similarity-driven weighting  
- **Scalable**: Effective for long tables under token constraints

---

## Citation

If you find this work useful, please cite:

```bibtex
@misc{hsu2026starsemantictablerepresentation,
      title={STAR: Semantic Table Representation with Header-Aware Clustering and Adaptive Weighted Fusion}, 
      author={Shui-Hsiang Hsu and Tsung-Hsiang Chou and Chen-Jui Yu and Yao-Chung Fan},
      year={2026},
      eprint={2601.15860},
      archivePrefix={arXiv},
      primaryClass={cs.IR},
      url={https://arxiv.org/abs/2601.15860}, 
}
```
## Acknowledgments
This research was supported by NSTC 114-2634-F-005-002 (Smart Sustainable New Agriculture Research Center, SMARTer), project no. 112-2221-E-005-075-MY3, and Delta Research Center.

## License
This project is licensed under the CC BY 4.0 License.
