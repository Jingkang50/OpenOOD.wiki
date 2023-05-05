*  **New methods**
    * Mahalanobis detector that only uses the penultimate layer's features (named `MDS` or `mds`). In v1 the implemented MDS detector uses feature ensemble (i.e., collects multiple intermediate layers' features) and is now renamed to `MDSEns` or `mds_ensemble`. Empirically we find that `MDS` outperforms `MDSEns`. [Paper](https://papers.nips.cc/paper/2018/hash/abdeb6f575ac5c6676b747bca8d09cc2-Abstract.html)
    * [Relative Mahalanobis](https://arxiv.org/abs/2106.09022) (named `RMDS` or `rmds`).
    * [RotPred](https://papers.nips.cc/paper/2019/hash/a2b15837edac15df90721968986f7f8e-Abstract.html) (NeurIPS'19)
    * Cutout, RandAugment, AugMix, DeepAugment
    * [MixOE](https://openaccess.thecvf.com/content/WACV2023/html/Zhang_Mixture_Outlier_Exposure_Towards_Out-of-Distribution_Detection_in_Fine-Grained_Environments_WACV_2023_paper.html) (WACV'23)
    * [RegMixup](https://openreview.net/forum?id=5j6fWcPccO) (ICLR'23)
    * [RankFeat](https://openreview.net/forum?id=-deKNiSOXLG) (NeurIPS'22)
    * [ASH](https://openreview.net/forum?id=ndYXTEL6cZz) (ICLR'23)
    * [SHE](https://openreview.net/forum?id=KkazG4lgKL) (ICLR'23)
    * [CIDER](https://openreview.net/forum?id=aEFaE0W5pAd) (ICLR'23)
    * [NPOS](https://openreview.net/forum?id=JHklpEZqduQ) (ICLR'23)

* **Fixed bugs and improved efficiency for several methods**
    * The OOD evaluator's automatic hyperparameter search pipeline was wrong (see [#156](../../issues/156))
    * Previous evaluation of certain methods (e.g., KLM) used ID/OOD **test** samples for setup or hyperparameter search.
    * Improved efficiency and removed redundancy for several postprocessors.
    * Fixed OE training bugs and recovered the expected performance (in v1's report the performance was bad).
    * ODIN and G-ODIN's postprocessors were using CIFAR-10's input standard deviation for all datasets.
    * Enabled seeding for multiple independent training runs.
    * Added validation for OpenGAN training.
    * Fixed the wrong loss of MCD training.
    * Fixed several bugs in the whole pipeline.
    * Enabled hyperparameter search for ReAct and KNN. The search list is taken from the papers.
    * The "class_labels" in the provided imglist files of MOS ([here](../../issues/120)) are wrong. Also, MOS's code is designed to work with fine-tuning; training from scratch (which was the case in v1 implementation) won't work desirably. MOS evaluator was also wrong: Val ID rather than test ID data was used. 

* **A unified, easy-to-use evaluator**
    * We introduced a new evaluator with which you can get OOD detection results as long as you 1) provide a pre-trained base classifier, 2) specify the ID dataset the classifier is trained upon, and 3) specify or provide a desired postprocessor (e.g., MSP). The evaluator encodes pre-defined OOD data splits to ensure fair and consistent evaluation. It also handles full-spectrum detection.
    * Check out this [tutorial (to be updated)](../blob/main/example_imagenet_eval.ipynb)! 

* **Reconfigure data splits**
    * **Validation OOD splits.** In v1 the OOD validation samples leaked information about OOD test samples. For example, the val OOD split for CIFAR-10 contained samples from all 100 categories of CIFAR-100. What is more realistic is that the val OOD categories do not overlap with the test OOD distributions. To this end, we randomly selected 20 categories from Tiny ImageNet (TIN) test OOD split to serve as the new val OOD split for CIFAR-10/100. The picked 20 categories are removed from the original TIN test OOD split.
    * **OE data.** In v1 the OE data for CIFAR overlaped with TIN test OOD split: All 10000 training images from TIN which cover all 200 TIN categories were used in OE training. In v1.5, we started from the 800 remaining categories of ImageNet (apart from the 200 categories of TIN) and filtered out categories that may relate to CIFAR-10/100 based on WordNet. This results in a dataset with 597 categories, which we use as the new OE dataset for CIFAR experiments.
    * **ImageNet OOD splits.** We first removed MNIST and SVHN from the far-OOD splits as these low-resolution images of numerical digits are too far away from ImageNet in both non-semantic and semantic aspects and do not represent a meaningful test. We also removed ImageNet-O from the near-OOD splits, as it was adversarially constructed by targeting the MSP detector on a ResNet-50 model and is known to cause biased evaluation for other detectors and models [reference](https://openreview.net/forum?id=Iuubb9W6Jtk). Instead, we added images carefully selected from ImageNet-21K by [reference](https://arxiv.org/abs/2110.06207v1) to near-OOD splits. We also add Places and SUN from the MOS paper which are commonly used to evaluate ImageNet models in the literature. Finally, we reorganize the near-OOD and far-OOD splits based on difficulty. For ImageNet which consists of 1000 diverse visual categories, it's difficult to define "near-OOD" or "far-OOD"; it's more like "hard-OOD" and "easy-OOD".
    * **ImageNet-200 ID dataset.** In our experiments we identified that methods can show distinct patterns when shifting from small-scale datasets (e.g., CIFAR) to large-scale datasets (ImageNet). While ImageNet results are definitely more meaningful, the full ImageNet-1K could still be too large for quick development, especially for training methods. Therefore we introduced the ImageNet-200 as a new ID dataset by sampling 200 categories from ImageNet-1K (it shares the same 200 categories as in ImageNet-R). The OOD splits for ImageNet-200 are exactly the same as those for ImageNet-1K, which allows for a straight comparison (between ImageNet-200 and ImageNet-1K) to demonstrate methods' scalability.

* **A leaderboard with more accurate, comprehensive results**
    * We are hosting a leaderboard webpage (see [here](https://zjysteven.github.io/OpenOOD/) for a preview) to track SOTA performance and progress of the whole OOD detection community (currently focusing on image classification).

* **New architectures support for ImageNet-1K**
    * ViT-B-16, Swin-T