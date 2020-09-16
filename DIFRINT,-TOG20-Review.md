# Deep Iterative Frame Interpolation for Full-frame Video Stabilization  
JINSOO CHOI and IN SO KWEON, KAIST, Republic of Korea  
[TOG20](https://arxiv.org/pdf/1909.02641.pdf)   
[ICCVW19](https://ieeexplore.ieee.org/abstract/document/9022415)

## Introduction

Approaches: 
- 3D (Liu et al., [2009](http://gvv.mpi-inf.mpg.de/teaching/gvv_seminar_2012/papers/Content-Preserving%20Warps%20for%203D%20Video%20Stabilization.pdf), [2012](https://ieeexplore.ieee.org/document/6247662); Zhou et al., [2013](https://ieeexplore.ieee.org/document/6619142))
- 2.5D (Liu et al., [2011](http://web.cecs.pdx.edu/~fliu/project/subspace_stabilization/), [2013a](http://web.cecs.pdx.edu/~fliu/project/joint-subspace/); Goldstein and Fattal, [2012](https://www.cse.huji.ac.il/~raananf/projects/stab/paper.pdf))
- 2D (Liu et al., [SteadyFlow 2014](https://ieeexplore.ieee.org/document/6909932?arnumber=6909932), [Meshflow 2016](http://www.liushuaicheng.org/eccv2016/meshflow.pdf)/[poster](http://www.eccv2016.org/files/posters/P-4A-28.pdf)/[github](https://github.com/sudheerachary/Mesh-Flow-Video-Stabilization), [2013b](http://www.liushuaicheng.org/SIGGRAPH2013/index.htm)/[github](https://github.com/SuTanTank/BundledCameraPathVideoStabilization))
- Deep learning-based (Wang et al., [2018](https://github.com/cxjyxxme/deep-online-video-stabilization-deploy); Xu et al., [2018](https://onlinelibrary.wiley.com/doi/full/10.1111/cgf.13566)/[github](https://github.com/mindazhao/Deep-Video-Stabilization-Using-Adversarial-Networks)) approaches

대부분의 기존 video stabilization methods는 후처리로 비디오를 오프라인에서 안정화시킨다. 오프라인 방법은 일반적으로 온라인 방법에 비해 안정화 결과가 좋지만 최근 딥러닝 기반 접근법은 유망한 품질을 보여주었다. 딥러닝 기반 방법은 supervised approach를 취하므로 unstable (shaky)과 stable (motion smoothed) 비디오 쌍 데이터가 필요하다. 따라서 불안정하고 안정적인 카메라가 동일한 장면을 동시에 캡처한 데이터셋 (Wang et al., [2018](https://ieeexplore.ieee.org/document/8554287))을 활용한다. 또한 딥러닝 방법을 포함한 대부분의 video stabilization approaches는 일시적으로 missing view 때문에 프레임 경계를 crop할 필요가 있다. 카메라 흔들림은 인접한 프레임과 대조적으로 프레임 경계에서 일시적으로 content가 누락되는 원인이 된다 ( (c)). 따라서 대부분의 최신 방법들은 프레임 경계를 자른다. cropping은 content의 손실과 불가피한 줌인 효과를 야기하는데, 비디오 안정화 연구의 주요 목표 중 하나가 과도한 cropping을 줄이는 것이다.

![Fig1](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig1.png)
