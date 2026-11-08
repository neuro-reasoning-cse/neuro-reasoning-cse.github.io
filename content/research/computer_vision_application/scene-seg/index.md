---
title: "Image Generation and Enhancement"
weight: 10


subprojects:
- title: "Sparse All-Layer Connector for Domain Generalised Semantic Segmentation"
  img: "subtopics/SALC.png"
  url: "https://arxiv.org/abs/2610.15660"
  abstract: "Domain generalised semantic segmentation has recently benefited from combining multiple foundation models, such as vision-language and vision foundation models. Existing  approaches share a common design choice: cross-model fusion is restricted to depth-aligned layers, implicitly assuming that mutually beneficial information resides at the same depth across models. However, foundation models pretrained under different objectives may develop distinct representation hierarchies, making the optimality of depth-aligned fusion questionable. Motivated by this, we propose a Sparse All-Layer Connector (SALC) that enables each layer to access information from preceding layers of another model. As the number of accessible layers grows with depth, dense aggregation may hurt generalisation. SALC therefore learns to adaptively select a sparse subset of informative layers. We further introduce a candidate dropout regularisation that strengthens sparsity and encourages SALC to explore diverse layers, leading to more robust selection. Across four foundation model combinations and three evaluation settings, the proposed design demonstrates stronger generalisation than conventional depth-aligned fusion."

- title: "Hierarchical Prompt Injector for Domain Generalization Segmentation" 
  img: "subtopics/HPI.png" 
  url: "https://link.springer.com/chapter/10.1007/978-3-032-37092-1_17"
  abstract: "Domain Generalized Semantic Segmentation (DGSS) is achallenging task, as vision models often rely on low-level appearancecues that change across domains. In contrast, structural attributes ex-hibit cross-domain stability, motivating the use of structural priors forDGSS. Existing methods use prompt learning to transfer such priorsinto DGSS models, but typically encode each class as a single holistic prompt. We address this with Spatial Hierarchical Prompts (SHP) that en-rich each class with region-level geometric anchors capturing structuralappearance from distinct viewing angles, ensuring complementary cov-erage under arbitrary viewpoints. Additionally, we propose the Hier-archical Prompt Injector (HPI), which enables spatially adaptiveprompt injection in foundation. Considering the difficulty of learning spatially and semanti-cally aware prompt injection, we further introduce auxiliary supervi-sion to align hierarchical prompts with their corresponding object re-gions."


- title: "A Simple Recipe for Leveraging Dual Foundation Models in Domain Generalised Semantic Segmentation" 
  img: "subtopics/GIAdapter.png" 
  url: "https://2026.ieee-iros.org/program/contributed_talks/#47384d:371"
  abstract: "Domain generalised semantic segmentation (DGSS) is important for practical applications. Large-scale pretrained models have shown robustness in feature extraction and understanding, making them a strong foundation for DGSS. However, most existing methods rely on a single pretrained backbone, overlooking the complementary features between distinct pretrained algorithms, such as Vision Language Models (VLMs) and Vision Foundation Models (VFMs). Prior studies have attempted to ensemble VLMs and VFMs using token fusion, such as Attention or Mamba, but often incur unnecessary complexity or limited effectiveness. In this work, we rethink the collaboration between pretrained models and propose a simple yet effective gating-based fusion framework that adaptively regulates the token contributions of VLMs and VFMs at the token level. This perspective shifts the collaboration between the two models from direct token fusion (e.g., Attention or Mamba) to gating interaction, where tokens from both models interact only to learn the gating weights."
  
---
