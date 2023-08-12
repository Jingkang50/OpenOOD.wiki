# OOD & OSR papers
The methods that are available in OpenOOD v1.5 have the `Alias` and `Group` attribute, where `Alias` is the name of the method, and `Group` is the category the method falls into (e.g., post-hoc or training method).

| Year | Venue | Title | Alias | Group |
|:---: |:-----:|:----: |:----: |:--------------:|
| 2016 | CVPR | [Towards open-set deep networks](https://openaccess.thecvf.com/content_cvpr_2016/papers/Bendale_Towards_Open_Set_CVPR_2016_paper.pdf) | OpenMax | post-hoc |
| 2017 | ICLR | [A simple baseline for detecting out-of-distribution and misclassified examples](https://openreview.net/forum?id=Hkg4TI9xl) | MSP | post-hoc |
| 2017 | CVPR | [Incremental Kernel Null Space Discriminant Analysis for Novelty Detection](https://openaccess.thecvf.com/content_cvpr_2017/html/Liu_Incremental_Kernel_Null_CVPR_2017_paper.html) |  |  |
| 2017 | ICML | [On Calibration of Modern Neural Networks](https://proceedings.mlr.press/v70/guo17a.html) | TempScale | post-hoc |
| 2017 | NeurIPS | [Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles](https://papers.nips.cc/paper/2017/hash/9ef2ed4b7fd2c810847ffa5fa85bce38-Abstract.html) |  |  |
| 2018 | ICLR | [Training Confidence-calibrated Classifiers for Detecting Out-of-Distribution Samples](https://openreview.net/forum?id=ryiAv2xAZ) |  |  |
| 2018 | ICLR | [Enhancing The Reliability of Out-of-distribution Image Detection in Neural Networks](https://openreview.net/forum?id=H1VGkIxRZ) | ODIN | post-hoc |
| 2018 | CVPR | [Hierarchical Novelty Detection for Visual Object Recognition](https://openaccess.thecvf.com/content_cvpr_2018/html/Lee_Hierarchical_Novelty_Detection_CVPR_2018_paper.html) |  |  |
| 2018 | ICML | [Open Category Detection with PAC Guarantees](http://proceedings.mlr.press/v80/liu18e.html) |  |  |
| 2018 | ECCV | [Open Set Learning with Counterfactual Images](https://openaccess.thecvf.com/content_ECCV_2018/html/Lawrence_Neal_Open_Set_Learning_ECCV_2018_paper.html) |  |  |
| 2018 | ECCV | [Out-of-Distribution Detection Using an Ensemble of Self Supervised Leave-out Classifiers](https://openaccess.thecvf.com/content_ECCV_2018/html/Apoorv_Vyas_Out-of-Distribution_Detection_Using_ECCV_2018_paper.html) |  | |
| 2018 | NeurIPS | [Out-of-Distribution Detection using Multiple Semantic Label Representations](https://papers.nips.cc/paper/2018/hash/2151b4c76b4dcb048d06a5c32942b6f6-Abstract.html) |  | |
| 2018 | NeurIPS | [Generative Probabilistic Novelty Detection with Adversarial Autoencoders](https://papers.nips.cc/paper/2018/file/5421e013565f7f1afa0cfe8ad87a99ab-Paper.pdf) |  | |
| 2018 | NeurIPS | [Deep Anomaly Detection Using Geometric Transformations](https://papers.nips.cc/paper/2018/hash/5e62d03aec0d17facfc5355dd90d441c-Abstract.html) |  | |
| 2018 | NeurIPS | [A Simple Unified Framework for Detecting Out-of-Distribution Samples and Adversarial Attacks](https://papers.nips.cc/paper/2018/hash/abdeb6f575ac5c6676b747bca8d09cc2-Abstract.html) | MDS / MDSEns | post-hoc |
| 2018 | arXiv | [Learning confidence for out-of-distribution detection in neural networks](https://arxiv.org/pdf/1802.04865.pdf) | ConfBranch | training |
| 2019 | ICLR | [Deep Anomaly Detection with Outlier Exposure](https://openreview.net/forum?id=HyxCxhRcY7) | OE | training (w/ outliers) |
| 2019 | ICLR | [Imagenet-trained CNNs are biased towards texture; increasing shape bias improves accuracy and robustness](https://openreview.net/forum?id=Bygh9j09KX) | StyleAugment | data augmentation |
| 2019 | CVPR | [C2AE: Class Conditioned Auto-Encoder for Open-Set Recognition](https://openaccess.thecvf.com/content_CVPR_2019/html/Oza_C2AE_Class_Conditioned_Auto-Encoder_for_Open-Set_Recognition_CVPR_2019_paper.html) |  | |
| 2019 | CVPR | [Large-Scale Long-Tailed Recognition in an Open World](https://openaccess.thecvf.com/content_CVPR_2019/html/Liu_Large-Scale_Long-Tailed_Recognition_in_an_Open_World_CVPR_2019_paper.html) |  | |
| 2019 | CVPR | [Classification-Reconstruction Learning for Open-Set Recognition](https://openaccess.thecvf.com/content_CVPR_2019/papers/Yoshihashi_Classification-Reconstruction_Learning_for_Open-Set_Recognition_CVPR_2019_paper.pdf) |  | |
| 2019 | CVPR | [Deep Transfer Learning for Multiple Class Novelty Detection](https://openaccess.thecvf.com/content_CVPR_2019/html/Perera_Deep_Transfer_Learning_for_Multiple_Class_Novelty_Detection_CVPR_2019_paper.html) |  | |
| 2019 | ICML | [Using Pre-Training Can Improve Model Robustness and Uncertainty](https://proceedings.mlr.press/v97/hendrycks19a.html) |  | |
| 2019 | ICCV | [Unsupervised Out-of-Distribution Detection by Maximum Classifier Discrepancy](https://openaccess.thecvf.com/content_ICCV_2019/html/Yu_Unsupervised_Out-of-Distribution_Detection_by_Maximum_Classifier_Discrepancy_ICCV_2019_paper.html) | MCD | training (w/ outliers) |
| 2019 | NeurIPS | [Using Self-Supervised Learning Can Improve Model Robustness and Uncertainty](https://papers.nips.cc/paper/2019/hash/a2b15837edac15df90721968986f7f8e-Abstract.html) | RotPred | training |
| 2019 | NeurIPS | [Likelihood Ratios for Out-of-Distribution Detection](https://papers.nips.cc/paper/2019/hash/1e79596878b2320cac26dd792a6c51c9-Abstract.html) |  | |
| 2019 | NeurIPS | [A Simple Baseline for Bayesian Uncertainty in Deep Learning](https://papers.nips.cc/paper/2019/hash/118921efba23fc329e6560b27861f0c2-Abstract.html) |  | |
| 2019 | NeurIPS | [On Mixup Training: Improved Calibration and Predictive Uncertainty for Deep Neural Networks](https://papers.nips.cc/paper/2019/hash/36ad8b5f42db492827016448975cc22d-Abstract.html) | | |
| 2020 | ICLR | [Input Complexity and Out-of-distribution Detection with Likelihood-based Generative Models](https://openreview.net/forum?id=SyxIWpVYvr) |  | |
| 2020 | ICLR | [RaPP: Novelty Detection with Reconstruction along Projection Pathway](https://openreview.net/forum?id=HkgeGeBYDB) |  | |
| 2020 | ICLR | [Robust anomaly detection and backdoor attack detection via differential privacy](https://openreview.net/forum?id=SJx0q1rtvS) |  | |
| 2020 | ICLR | [Novelty Detection Via Blurring](https://openreview.net/forum?id=ByeNra4FDB) |  |  |
| 2020 | ICLR | [AugMix: A Simple Data Processing Method to Improve Robustness and Uncertainty](https://openreview.net/forum?id=S1gmrxHFvB) | AugMix | data augmentation |
| 2020 | CVPR | [Generalized ODIN: Detecting Out-of-Distribution Image Without Learning From Out-of-Distribution Data](https://openaccess.thecvf.com/content_CVPR_2020/html/Hsu_Generalized_ODIN_Detecting_Out-of-Distribution_Image_Without_Learning_From_Out-of-Distribution_Data_CVPR_2020_paper.html) | G-ODIN | training |
| 2020 | CVPR | [Conditional Gaussian Distribution Learning for Open Set Recognition](https://openaccess.thecvf.com/content_CVPR_2020/html/Sun_Conditional_Gaussian_Distribution_Learning_for_Open_Set_Recognition_CVPR_2020_paper.html) |  |  |
| 2020 | CVPR | [Generative-Discriminative Feature Representations for Open-Set Recognition](https://openaccess.thecvf.com/content_CVPR_2020/html/Perera_Generative-Discriminative_Feature_Representations_for_Open-Set_Recognition_CVPR_2020_paper.html) |  |  |
| 2020 | CVPR | [Deep Residual Flow for Out of Distribution Detection](https://openaccess.thecvf.com/content_CVPR_2020/html/Zisselman_Deep_Residual_Flow_for_Out_of_Distribution_Detection_CVPR_2020_paper.html) |  |  |
| 2020 | ICML | [Detecting Out-of-Distribution Examples with Gram Matrices](https://proceedings.mlr.press/v119/sastry20a.html) | Gram | post-hoc |
| 2020 | ECCV | [Adversarial Robustness on In- and Out-Distribution Improves Explainability](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/5331_ECCV_2020_paper.php) |  |  |
| 2020 | ECCV | [Utilizing Patch-level Category Activation Patterns for Multiple Class Novelty Detection](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/1139_ECCV_2020_paper.php) |  |  |
| 2020 | ECCV | [Hybrid Models for Open Set Recognition](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/5859_ECCV_2020_paper.php) |  |  |
| 2020 | NeurIPS | [Towards Maximizing the Representation Gap between In-Domain & Out-of-Distribution Examples](https://papers.nips.cc/paper/2020/hash/68d3743587f71fbaa5062152985aff40-Abstract.html) |  |  |
| 2020 | NeurIPS | [Why Normalizing Flows Fail to Detect Out-of-Distribution Data](https://papers.nips.cc/paper/2020/hash/ecb9fe2fbb99c31f567e9823e884dbec-Abstract.html) |  |  |
| 2020 | NeurIPS | [Likelihood Regret: An Out-of-Distribution Detection Score For Variational Auto-encoder](https://papers.nips.cc/paper/2020/hash/eddea82ad2755b24c4e168c5fc2ebd40-Abstract.html) |  |  |
| 2020 | NeurIPS | [Understanding Anomaly Detection with Deep Invertible Networks through Hierarchies of Distributions and Features](https://papers.nips.cc/paper/2020/hash/f106b7f99d2cb30c3db1c3cc0fde9ccb-Abstract.html) |  |  |
| 2020 | NeurIPS | [Posterior Network: Uncertainty Estimation without OOD Samples via Density-Based Pseudo-Counts](https://papers.nips.cc/paper/2020/hash/0eac690d7059a8de4b48e90f14510391-Abstract.html) |  |  |
| 2020 | NeurIPS | [Simple and Principled Uncertainty Estimation with Deterministic Deep Learning via Distance Awareness](https://papers.nips.cc/paper/2020/hash/543e83748234f7cbab21aa0ade66565f-Abstract.html) |  |  |
| 2020 | NeurIPS | [Energy-based Out-of-distribution Detection](https://papers.nips.cc/paper/2020/hash/f5496252609c43eb8a3d147ab9b9c006-Abstract.html) | EBO | post-hoc |
| 2020 | NeurIPS | [CSI: Novelty Detection via Contrastive Learning on Distributionally Shifted Instances](https://papers.nips.cc/paper/2020/hash/8965f76632d7672e7d3cf29c87ecaa0c-Abstract.html) | CSI | training |
| 2020 | NeurIPS | [RandAugment: Practical Automated Data Augmentation with a Reduced Search Space](https://papers.nips.cc/paper_files/paper/2020/hash/d85b63ef0ccb114d0a3bb7b7d808028f-Abstract.html) | RandAugment | data augmentation |
| 2020 | AAAI | [Self-Supervised Learning for Generalizable Out-of-Distribution Detection](https://ojs.aaai.org/index.php/AAAI/article/view/5966) |  |  |
| 2020 | AAAI | [Uncertainty-Aware Deep Classifiers using Generative Models](https://arxiv.org/pdf/2006.04183.pdf) |  |  |
| 2021 | arXiv | [A simple fix to mahalanobis distance for improving near-ood detection](https://arxiv.org/pdf/2106.09022.pdf) | RMDS | post-hoc |
| 2021 | ICLR | [Multiscale Score Matching for Out-of-Distribution Detection](https://openreview.net/forum?id=xoHdgbQJohv) |  |  |
| 2021 | ICLR | [SSD: A Unified Framework for Self-Supervised Outlier Detection](https://openreview.net/forum?id=v5gjXpmR8J) |  |  |
| 2021 | CVPR | [MOOD: Multi-Level Out-of-Distribution Detection](https://openaccess.thecvf.com/content/CVPR2021/html/Lin_MOOD_Multi-Level_Out-of-Distribution_Detection_CVPR_2021_paper.html) |  |  |
| 2021 | CVPR | [MOS: Towards Scaling Out-of-Distribution Detection for Large Semantic Space](https://openaccess.thecvf.com/content/CVPR2021/html/Huang_MOS_Towards_Scaling_Out-of-Distribution_Detection_for_Large_Semantic_Space_CVPR_2021_paper.html) | MOS | training |
| 2021 | CVPR | [Natural Adversarial Examples](https://openaccess.thecvf.com/content/CVPR2021/html/Hendrycks_Natural_Adversarial_Examples_CVPR_2021_paper.html) |  |  |
| 2021 | CVPR | [Out-of-Distribution Detection Using Union of 1-Dimensional Subspaces](https://openaccess.thecvf.com/content/CVPR2021/html/Zaeemzadeh_Out-of-Distribution_Detection_Using_Union_of_1-Dimensional_Subspaces_CVPR_2021_paper.html) |  |  |
| 2021 | CVPR | [Learning Deep Classifiers Consistent With Fine-Grained Novelty Detection](https://openaccess.thecvf.com/content/CVPR2021/html/Cheng_Learning_Deep_Classifiers_Consistent_With_Fine-Grained_Novelty_Detection_CVPR_2021_paper.html) |  |  |
| 2021 | CVPR | [Counterfactual Zero-Shot and Open-Set Visual Recognition](https://openaccess.thecvf.com/content/CVPR2021/html/Yue_Counterfactual_Zero-Shot_and_Open-Set_Visual_Recognition_CVPR_2021_paper.html) |  |  |
| 2021 | CVPR | [Learning Placeholders for Open-Set Recognition](https://openaccess.thecvf.com/content/CVPR2021/html/Zhou_Learning_Placeholders_for_Open-Set_Recognition_CVPR_2021_paper.html) |  |  |
| 2021 | ICML | [Learning Bounds for Open-Set Learning](https://proceedings.mlr.press/v139/fang21c.html) |  |  |
| 2021 | ICCV | [CODEs: Chamfer Out-of-Distribution Examples Against Overconfidence Issue](https://openaccess.thecvf.com/content/ICCV2021/html/Tang_CODEs_Chamfer_Out-of-Distribution_Examples_Against_Overconfidence_Issue_ICCV_2021_paper.html) |  |  |
| 2021 | ICCV | [Conditional Variational Capsule Network for Open Set Recognition](https://openaccess.thecvf.com/content/ICCV2021/html/Guo_Conditional_Variational_Capsule_Network_for_Open_Set_Recognition_ICCV_2021_paper.html) |  |  |
| 2021 | ICCV | [Energy-Based Open-World Uncertainty Modeling for Confidence Calibration](https://openaccess.thecvf.com/content/ICCV2021/html/Wang_Energy-Based_Open-World_Uncertainty_Modeling_for_Confidence_Calibration_ICCV_2021_paper.html) |  |  |
| 2021 | ICCV | [Semantically Coherent Out-of-Distribution Detection](https://openaccess.thecvf.com/content/ICCV2021/html/Yang_Semantically_Coherent_Out-of-Distribution_Detection_ICCV_2021_paper.html) | UDG | training (w/ outliers) |
| 2021 | ICCV | [OpenGAN: Open-Set Recognition via Open Data Generation](https://openaccess.thecvf.com/content/ICCV2021/html/Kong_OpenGAN_Open-Set_Recognition_via_Open_Data_Generation_ICCV_2021_paper.html) | OpenGAN | post-hoc |
| 2021 | ICCV | [The Many Faces of Robustness: A Critical Analysis of Out-of-Distribution Generalization](https://openaccess.thecvf.com/content/ICCV2021/html/Hendrycks_The_Many_Faces_of_Robustness_A_Critical_Analysis_of_Out-of-Distribution_ICCV_2021_paper.html) | DeepAugment | data augmentation |
| 2021 | NeurIPS | [ReAct: Out-of-distribution Detection With Rectified Activations](https://papers.nips.cc/paper/2021/hash/01894d6f048493d2cacde3c579c315a3-Abstract.html) | ReAct | post-hoc |
| 2021 | NeurIPS | [On the Importance of Gradients for Detecting Distributional Shifts in the Wild](https://papers.nips.cc/paper/2021/hash/063e26c670d07bb7c4d30e6fc69fe056-Abstract.html) | GradNorm | post-hoc |
| 2021 | NeurIPS | [Single Layer Predictive Normalized Maximum Likelihood for Out-of-Distribution Detection](https://papers.nips.cc/paper/2021/hash/093b60fd0557804c8ba0cbf1453da22f-Abstract.html) |  |  |
| 2021 | NeurIPS | [Exploring the Limits of Out-of-Distribution Detection](https://papers.nips.cc/paper/2021/hash/3941c4358616274ac2436eacf67fae05-Abstract.html) |  |  |
| 2021 | NeurIPS | [Locally Most Powerful Bayesian Test for Out-of-Distribution Detection using Deep Generative Models](https://papers.nips.cc/paper/2021/hash/7d3e28d14440d6c07f73b7557e3d9602-Abstract.html) |  |  |
| 2021 | AAAI | [Open-Set Recognition with Gaussian Mixture Variational Autoencoders](https://arxiv.org/abs/2006.02003) |  |  |
| 2021 | TPAMI | [Adversarial reciprocal points learning for open set recognition](https://arxiv.org/pdf/2103.00953.pdf) | ARPL | training |
| 2022 | ICLR | [Open-Set Recognition: A Good Closed-Set Classifier is All You Need](https://openreview.net/forum?id=5hLP5JY9S2d) |  |  |
| 2022 | ICLR | [Igeood: An Information Geometry Approach to Out-of-Distribution Detection](https://openreview.net/forum?id=mfwdY3U_9ea) |  |  |
| 2022 | ICLR | [Revisiting flow generative models for Out-of-distribution detection](https://openreview.net/forum?id=6y2KBh-0Fd9) |  |  |
| 2022 | ICLR | [A Statistical Framework for Efficient Out of Distribution Detection in Deep Neural Networks](https://openreview.net/forum?id=Oy9WeuZD51) |  |  |
| 2022 | ICLR | [VOS: Learning What You Don't Know by Virtual Outlier Synthesis](https://openreview.net/forum?id=TW7d65uYu5M) | VOS | training |
| 2022 | CVPR | [ViM: Out-of-Distribution With Virtual-Logit Matching](https://openaccess.thecvf.com/content/CVPR2022/html/Wang_ViM_Out-of-Distribution_With_Virtual-Logit_Matching_CVPR_2022_paper.html) | VIM | post-hoc |
| 2022 | CVPR | [PixMix: Dreamlike Pictures Comprehensively Improve Safety Measures](https://openaccess.thecvf.com/content/CVPR2022/html/Hendrycks_PixMix_Dreamlike_Pictures_Comprehensively_Improve_Safety_Measures_CVPR_2022_paper.html) | PixMix | data augmentation |
| 2022 | CVPR | [Deep Hybrid Models for Out-of-Distribution Detection](https://openaccess.thecvf.com/content/CVPR2022/html/Cao_Deep_Hybrid_Models_for_Out-of-Distribution_Detection_CVPR_2022_paper.html) |  |  |
| 2022 | ICML | [POEM: Out-of-Distribution Detection with Posterior Sampling](https://proceedings.mlr.press/v162/ming22a.html) |  |  |
| 2022 | ICML | [Breaking Down Out-of-Distribution Detection: Many Methods Based on OOD Training Data Estimate a Combination of the Same Core Quantities](https://proceedings.mlr.press/v162/bitterwolf22a.html) |  |  |
| 2022 | ICML | [Scaling out-of-distribution detection for real-world settings](https://proceedings.mlr.press/v162/hendrycks22a.html) | MLS, KLM | post-hoc |
| 2022 | ICML | [Out-of-Distribution Detection with Deep Nearest Neighbors](https://proceedings.mlr.press/v162/sun22d.html) | KNN | post-hoc |
| 2022 | ICML | [Mitigating Neural Network Overconfidence with Logit Normalization](https://proceedings.mlr.press/v162/wei22d.html) | LogitNorm | training |
| 2022 | ECCV | [DICE: Leveraging Sparsification for Out-of-Distribution Detection](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/4405_ECCV_2022_paper.php) | DICE | post-hoc |
| 2022 | ECCV | [Out-of-Distribution Detection with Boundary Aware Learning](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/1414_ECCV_2022_paper.php) |  |  |
| 2022 | ECCV | [Out-of-Distribution Detection with Semantic Mismatch under Masking](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/2088_ECCV_2022_paper.php) |  |  |
| 2022 | ECCV | [Data Invariants to Understand Unsupervised Out-of-Distribution Detection](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/4951_ECCV_2022_paper.php) |  |  |
| 2022 | ECCV | [Towards Accurate Open-Set Recognition via Background-Class Regularization](https://www.ecva.net/papers/eccv_2022/papers_ECCV/html/7883_ECCV_2022_paper.php) |  |  |
| 2022 | NeurIPS | [Out-of-Distribution Detection via Conditional Kernel Independence Model](https://openreview.net/pdf?id=rTTh1RIn6E) |  | |
| 2022 | NeurIPS | [Your Out-of-Distribution Detection Method is Not Robust!](https://openreview.net/forum?id=YUEP3ZmkL1) |  |  |
| 2022 | NeurIPS | [Boosting Out-of-distribution Detection with Typical Features](https://openreview.net/forum?id=4maAiUt0A4) |  |  |
| 2022 | NeurIPS | [RankFeat: Rank-1 Feature Removal for Out-of-distribution Detection](https://openreview.net/forum?id=-deKNiSOXLG) | RankFeat | post-hoc |
| 2022 | NeurIPS | [Using Mixup as a Regularizer Can Surprisingly Improve Accuracy & Out-of-Distribution Robustness](https://openreview.net/forum?id=5j6fWcPccO) | RegMixup | data augmentation |
| 2022 | NeurIPS | [Watermarking for Out-of-distribution Detection](https://openreview.net/forum?id=6rhl2k1SUGs) |  |  |
| 2022 | NeurIPS | [Density-driven Regularization for Out-of-distribution Detection](https://openreview.net/forum?id=aZQJMVx8fk) |  |  |
| 2022 | NeurIPS | [Delving into Out-of-Distribution Detection with Vision-Language Representations](https://openreview.net/forum?id=KnCS9390Va) |  |  |
| 2022 | NeurIPS | [Out-of-Distribution Detection with An Adaptive Likelihood Ratio on Informative Hierarchical VAE](https://openreview.net/pdf?id=vMQ1V_z0TxU) |  |  |
| 2023 | WACV | [Mixture Outlier Exposure: Towards Out-of-Distribution Detection in Fine-Grained Environments](https://openaccess.thecvf.com/content/WACV2023/html/Zhang_Mixture_Outlier_Exposure_Towards_Out-of-Distribution_Detection_in_Fine-Grained_Environments_WACV_2023_paper.html) | MixOE | training (w/ outliers) |
| 2023 | ICLR | [Harnessing Out-Of-Distribution Examples via Augmenting Content and Style](https://openreview.net/forum?id=boNyg20-JDm) |  |  |
| 2023 | ICLR | [The Tilted Variational Autoencoder: Improving Out-of-Distribution Detection](https://openreview.net/forum?id=YlGsTZODyjz) |  |  |
| 2023 | ICLR | [Out-of-distribution Detection with Implicit Outlier Transformation](https://openreview.net/forum?id=hdghx6wbGuD) |  | |
| 2023 | ICLR | [Extremely Simple Activation Shaping for Out-of-Distribution Detection](https://openreview.net/forum?id=ndYXTEL6cZz) | ASH | post-hoc |
| 2023 | ICLR | [Out-of-Distribution Detection based on In-Distribution Data Patterns Memorization with Modern Hopfield Energy](https://openreview.net/forum?id=KkazG4lgKL) | SHE | post-hoc |
| 2023 | ICLR | [How to Exploit Hyperspherical Embeddings for Out-of-Distribution Detection?](https://openreview.net/forum?id=aEFaE0W5pAd) | CIDER | training |
| 2023 | ICLR | [Non-parametric Outlier Synthesis](https://openreview.net/forum?id=JHklpEZqduQ) | NPOS | training |
| 2023 | CVPR | [GEN: Pushing the Limits of Softmax-Based Out-of-Distribution Detection](https://openaccess.thecvf.com/content/CVPR2023/papers/Liu_GEN_Pushing_the_Limits_of_Softmax-Based_Out-of-Distribution_Detection_CVPR_2023_paper.pdf) | GEN | post-hoc |

# OOD benchmarks
## Overview

| ID | near-OOD | far-OOD | Covariate-shifted ID | Outliers for training |
|:---|:-----|:----|:----|:----|
| CIFAR-10 | CIFAR-100, Tiny ImageNet-200 | MNIST, SVHN, Textures, Places365 | N/A | Tiny ImageNet-597 |
| CIFAR-100 | CIFAR-10, Tiny ImageNet-200 | MNIST, SVHN, Textures, Places365 | N/A | Tiny ImageNet-597 |
| ImageNet-200 | SSB-hard, NINCO | iNaturalist, Textures, OpenImage-O | ImageNet-200-C, ImageNet-200-R, ImageNet-200-V2 | ImageNet-800 |
| ImageNet-1K | SSB-hard, NINCO | iNaturalist, Textures, OpenImage-O | ImageNet-C, ImageNet-R, ImageNet-V2 | N/A |

## Breakdown
CIFAR-10, CIFAR-100, Tiny ImageNet-200, MNIST, SVHN, Places365, and iNaturalist are commonly-used datasets. Here we describe the other less common ones.

- **Tiny ImageNet-597**: This is the dataset we use as outliers for CIFAR experiments. Basically we filter out many categories from ImageNet-1K to avoid overlap with test OOD data, resulting in 597 categories left. Then we apply the same processing as `ImageNet -> Tiny ImageNet` to create this Tiny ImageNet-597. Please see our [paper](https://arxiv.org/abs/2306.09301) or [this post](https://github.com/Jingkang50/OpenOOD/wiki/OpenOOD-v1.5-change-log) for details. 
- **[Textures](https://www.robots.ox.ac.uk/~vgg/data/dtd/)**: Also known as Describable Textures Dataset (DTD).
- **[ImageNet-C](https://github.com/hendrycks/robustness/tree/master/ImageNet-C)**: A variant of ImageNet with with common corruptions applied (e.g., motion blurring).
- **[ImageNet-R](https://github.com/hendrycks/imagenet-r/tree/master)**: A variant of ImageNet that has styles different than natural images (e.g., art paintings). It includes 200 categories of ImageNet.
- **[ImageNet-V2](https://github.com/modestyachts/ImageNetV2)**: A variant of ImageNet that has resampling shift.
- **ImageNet-200**: The 200-class subset of ImageNet-1K. The categories are the same as those in ImageNet-R.
- **ImageNet-200-C/R/V2**: The corresponding 200-class version of ImageNet-C/R/V2.
- **ImageNet-800**: The 800-class subset of ImageNet-1K that is disjoint with ImageNet-200. We use it as the outlier dataset for ImageNet-200 experiments.
- **[SSB-hard](https://openreview.net/forum?id=5hLP5JY9S2d)**: The hard split from SSB, which is curated by selecting "hard" categories from ImageNet-21K based on WordNet hierarchy.
- **[NINCO](https://arxiv.org/abs/2306.00826)**: A recent OOD dataset that is manually inspected to be strictly OOD w.r.t. ImageNet-1K.