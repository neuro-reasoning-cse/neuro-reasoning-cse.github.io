---
title: "Fairness, Debiasing and Robustness"
weight: 10


subprojects:
- title: "RLU: Mitigating bias in dermatological disease diagnosis via robust bias-opposing learning-by-unlearning"
  img: "subtopics/RLU.png"
  url: "https://www.sciencedirect.com/science/article/pii/S0031320326016249"
  abstract: "Ensuring group fairness in deep learning models is essential. However, medical imaging models often exhibit performance disparities acrossdemographic groups, raising concerns about their reliability and trustworthiness. We propose RLU, a medical image-oriented post-hoc bias mitigation framework that reducesunfair model behaviour without sensitive-attribute supervision or architectural modification. RLU uses minimal Projected Gradient Descent perturbations as biasexposing probes of locally shortcut-sensitive decision directions. These perturbation-derived samples are then used in a gradient-ascent machine unlearning objective to attenuate potentially spurious model sensitivity, while supervised retention on clean samples preserves diagnostic utility. Experiments on three dermatological disease datasets and two model architectures show that RLU achieves a favourable fairness–utility–efficiencytrade-off, with a median improvement of 100.8% in the fairness–utility trade-off and reductions of up to 98% in training time and 80% in memory cost." 

- title: "SynerGuard: A Robust Framework for Point Cloud Classification via Local Geometry and Spatial Topology" 
  img: "subtopics/SynerGuard.png" 
  url: "https://ieeexplore.ieee.org/document/11127583"
  abstract: "Point cloud recognition models are known to be vulnerable to adversarial attacks. The state-of-the-art defense solutions either focus on partial features of the point cloud, limiting their effectiveness, or rely heavily on known adversarial examples, reducing their generalizability, while others, like point cloud reconstruction, will degrade the classifier's accuracy on clean examples. To address this, we introduce SynerGuard, a novel robust point cloud classification framework mitigating adversarial attacks by considering comprehensive geometric and topological attributes of the point cloud, without relying on known adversarial examples while attaining classification accuracies on clean examples. We comprehensively test SynerGuard against seven attack types from three leading adversarial attack approaches on two widely used datasets, ModelNet40 and ShapeNetPart."

- title: "XTranPrune: eXplainability-Aware Transformer Pruning for Bias Mitigation in Dermatological Disease Classification" 
  img: "subtopics/XTranPrune.png" 
  url: "https://link.springer.com/chapter/10.1007/978-3-031-72117-5_70"
  abstract: "Numerous studies have demonstrated the effectiveness of deep learning models in medical image analysis. However, these models often exhibit performance disparities across different demographic cohorts, undermining their trustworthiness in clinical settings. While previous efforts have focused on bias mitigation techniques for traditional encoders, the increasing use of transformers in the medical domain calls for novel fairness enhancement methods. Additionally, the efficacy of explainability methods in improving model fairness remains unexplored. To address these gaps, we introduce XTranPrune, a bias mitigation method tailored for vision transformers. Leveraging state-of-the-art explainability techniques, XTranPrune generates a pruning mask to remove discriminatory modules while preserving performance-critical ones."
  
---
