# Description on Implemented Methods

## Draem

Overview: how does this method work?

Keypoints: 

`xxxxx.py`: In this file, you did xxx


## KDAD

**Overview**:\
train:\
 During the training stage, we introduce two vgg networks, one of which called source network is pretrained. For each training epoch, when id data is input, the differences in special layers between clone nwtwork and source network are obtained and loss is computed. By SGD, the clone network is optimised.\
test:\
During the testing stage, we evaluate the method of anomaly detection by roc_auc.

**Keypoints**:\
`train_ad_pipeline.py`: training stage\
`ad_test_pipeline.py`: testing stage\
`kdad_trainer.py`: trainer\
`kdad_evaluator.py`: evaluator\
`vggnet.py`: source and clone network\
`kdad_recorder.py`: recorder
