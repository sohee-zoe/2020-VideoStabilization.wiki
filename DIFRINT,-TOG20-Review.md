
# [Deep Iterative Frame Interpolation for Full-frame Video Stabilization](https://deepai.org/publication/deep-iterative-frame-interpolation-for-full-frame-video-stabilization)
JINSOO CHOI and IN SO KWEON, KAIST, Republic of Korea  
[TOG20](https://arxiv.org/pdf/1909.02641.pdf)  /  [ICCVW19](https://ieeexplore.ieee.org/abstract/document/9022415)  /  [github](https://github.com/jinsc37/DIFRINT)  
![](https://www.groundai.com/project/deep-iterative-frame-interpolation-for-full-frame-video-stabilization)

[Video Frame Interpolation -- Interpolation Operations](http://www.visionbib.com/bibliography/motion-i774vin1.html)  



## 1 Introduction

**Existing Approaches**: 
- 3D (Liu et al., [2009](http://gvv.mpi-inf.mpg.de/teaching/gvv_seminar_2012/papers/Content-Preserving%20Warps%20for%203D%20Video%20Stabilization.pdf), [2012](https://ieeexplore.ieee.org/document/6247662); Zhou et al., [2013](https://ieeexplore.ieee.org/document/6619142))
- 2.5D (Liu et al., [2011](http://web.cecs.pdx.edu/~fliu/project/subspace_stabilization/), [2013a](http://web.cecs.pdx.edu/~fliu/project/joint-subspace/); Goldstein and Fattal, [2012](https://www.cse.huji.ac.il/~raananf/projects/stab/paper.pdf))
- 2D (Liu et al., [SteadyFlow 2014](https://ieeexplore.ieee.org/document/6909932?arnumber=6909932), [Meshflow 2016](http://www.liushuaicheng.org/eccv2016/meshflow.pdf)/[poster](http://www.eccv2016.org/files/posters/P-4A-28.pdf)/[github](https://github.com/sudheerachary/Mesh-Flow-Video-Stabilization), [2013b](http://www.liushuaicheng.org/SIGGRAPH2013/index.htm)/[github](https://github.com/SuTanTank/BundledCameraPathVideoStabilization))
- Deep learning-based (Wang et al., [2018](https://github.com/cxjyxxme/deep-online-video-stabilization-deploy); Xu et al., [2018](https://onlinelibrary.wiley.com/doi/full/10.1111/cgf.13566)/[github](https://github.com/mindazhao/Deep-Video-Stabilization-Using-Adversarial-Networks)) approaches

대부분의 기존 video stabilization methods는 후처리로 비디오를 오프라인에서 안정화시킨다. 오프라인 방법은 일반적으로 온라인 방법에 비해 안정화 결과가 좋지만 최근 딥러닝 기반 접근법은 유망한 품질을 보여주었다. 딥러닝 기반 방법은 supervised approach를 취하므로 unstable (shaky)과 stable (motion smoothed) 비디오 쌍 데이터가 필요하다. 따라서 불안정하고 안정적인 카메라가 동일한 장면을 동시에 캡처한 데이터셋 (Wang et al., [2018](https://ieeexplore.ieee.org/document/8554287))을 활용한다. 또한 딥러닝 방법을 포함한 대부분의 video stabilization approaches는 일시적으로 missing view 때문에 프레임 경계를 crop할 필요가 있다. 카메라 흔들림은 인접한 프레임과 대조적으로 프레임 경계에서 일시적으로 content가 누락되는 원인이 된다 ( (c)). 따라서 대부분의 최신 방법들은 프레임 경계를 자른다. cropping은 content의 손실과 불가피한 줌인 효과를 야기하는데, 비디오 안정화 연구의 주요 목표 중 하나가 과도한 cropping을 줄이는 것이다.

![Fig1](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig1.png)


unsupervised 방식으로 훈련될 수 있어 대응되는 안정적인 GT를 필요로 하지 않는 deep framework를 제안한다. frame interpolation을 사용하여 프레임을 안정화함으로써 사실상 cropping을 제거한다. 기본적으로 deep framework는 두 개의 순차적인 프레임 (sequential frames)의 "중간" frame을 생성하는 것을 배운다. interpolation 관점에서 볼 때, synthesized midde (i.e. interpolated) frame은 두 개의 순차적인 프레임 사이에 캡처되었을 프레임을 나타낸다. 즉, interpolated frame은 프레임 간 모션(inter-frame motion)의 정확한 중간에 걸리는 것으로 가정되는 중간 프레임을 말한다 (Niklaus et al., 2017b; Niklaus and Liu, 2018). 따라서 Fig. 1 (b)와 같이 중간 프레임의 순차적 생성은 인접 프레임 사이의 spatial jitter를 감소시킨다. 직관적으로 frame interpolation은 공간 데이터 시퀀스(spatial data sequences)에 대한 시간 영역에서 liner interpolation (low-pass filter)으로 간주할 수 있다. liner interpolation을 여러 번 사용하면 안정화 효과가 더 강해진다. spatial data sequences (i.e frame sequences)의 경우 interpolation은 기본적으로 모든 픽셀의 정확한 절반 지점을 추정하고 Fig. 2와 같이 중간 프레임을 생성한다. 또한 중간 프레임 합성 (middle frame synthesis)의 주요 장점은 프레임 경계가 프레임 간 카메라 모션 사이에서 합성되어 일시적으로 missing view를 채우고 full-frame 기능을 제공한다. 게다가, deep architecture로 빠른 feed forwarding을 통해 거의 실시간 (15 fps)로 실행할 수 있다.

![Fig2](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig2.png)



**Contributions**:  
1. 거의 실시간으로 cropping 없이 full-frame video stabilization 가능하다.
2. unsupervised manner로 학습하여 안정적인 GT 비디오가 필요하지 않다.
3. frame interpolation 기법을 사용하여 시각적 왜곡 (wobbling artifacts)을 줄인다.


## 2 Related Work

**3D methods**: 안정화를 위해 3D 공간에서 카메라 궤적(trajectory)을 모델링한다.   
- Structure from Motion (SfM) (Liu et al., 2009),   
- depth information (Liu et al., 2012),   
- 3D plane constraints (Zhou et al., 2013),   
- projective 3D reconstruction (Buehler et al., 2001),   
- light field (Smith et al., 2009),   
- 3D rotation estimation via gyroscope (Karpenko et al., 2011; Bell et al., 2014; Ovrén and Forssén, 2015) 


**2.5D approaches**: 3D 모델의 부분 정보를 사용하며, 재구성 실패 차례를 처리할 수 있다.
- Liu et al., 2011: 3D constraints을 유지하기 위해 subspace constraints를 통해 long feature tracks를 smoothing 하는 반면,
- Liu et al., 2013a (extension): stereoscopic videos에 접근 방식을 적용
- Goldstein et al., 2012: epipolar transfer을 통해 feature track 길이를 향상시킨다.

3D 및 2.5D 방법의 장점은 강력한 안정화 효과를 제공한다. 


**2D methods**: 일반적으로 비디오 프레임에 2D linear transform을 적용하여 효율적이고 강건하게 수행된다.
- Early works  
  - Matsushita et al., 2006; Chen et al., 2008: motion smoothing을 위해 lowpass filter를 적용하는 동시에 motion inpainting을 통해 full-frame capabilities를 제공한다.
- Recent works 
  - Grundmann et al., [2011](https://ieeexplore.ieee.org/document/5995525) **L1-Stabilizer**: L1-norm optimization을 적용하여 cinematography motion으로 구성된 smooth camera path를 계산한다.
  - Grundmann et al., 2012: rolling shutter effects를 보상하기 위해 아이디어 확장
  - Liu et al., 2013b: 공간적으로 다양한 모션을 위해 multiple local camera paths의 camera trajectory를 모델링
  - Liu et al., [2014](http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.650.7509) **SteadyFlow**: feature tracks 보다 pixel profiles를 스무딩하는 것을 제안
  - Liu et al., [2016](https://link.springer.com/chapter/10.1007%2F978-3-319-46466-4_48) **MeshFlow**: mesh profiles의 보다 효과적인 smoothing으로 확장
  - Liu et al., 2017: video coding으로 확장
  - Huang et al., 2018: camera motion search의 효율성을 개선하기 위해 video coding 사용


**Other techniques**
- Wang et al., 2013: generate smooth camera motion을 위해 spatiotemporal optimization 적용
- Baie et al., 2014: generate smooth camera motion을 위해 user interaction 적용

**Online video stabilization methods**
- Liu et al., 2017, 2016; Wang et al., 2018; Xu et al., 2018: 모델에서 생성된 과거 프레임을 사용하여 현재의 안정화된 파라미터를 추정한다.

  - **Deep learning-based approaches**: 오프라인 방식이 더 나은 결과를 보여주지만 딥러닝 기반 접근 방식은 유망한 결과를 보여준다.
    - 명시적으로 camera path를 계산하는 대신 supervised learning approach을 모델링한다.
    - Wang et al., 2018: video stabilization를 위해 stability와 temporal loss terms를 정의하여 supervised learning framework을 제안한다. 이 작업은 labeled dataset (unstable & stable video sets)이 제공한다.
    - Xu et al., 2018: supervised manner로 학습된 adversarial network을 제안한다. 이 네트워크는 안정화된 프레임을 생성하기 위해 adversarial network를 통해 warping parameters를 추정한다.


DIFRINT는 2D 방법의 장점을 이어받아 deep frame interpolation라는 맥락에서 video stabilization을 수행한다. 이로 인해 왜곡이 최소화되는 반면, copping이 필요로하지 않다. 게다가, unspervised manner로 학습되고, GT 비디오를 필요로 하지 않는다.


## 3 Proposed Method: DIFRINT
이 접근법의 핵심 아이디어는 주어진 비디오의 두 프레임 사이에 순차적으로 중간 프레임을 통합하여 시각적 안정성을 가져오는 것이다. 2D 방법으로 간주될 수 있는데, 각 연속 프레임은 인접 프레임을 활용하여 frame interpolation을 거친다. 본문에서 interpolated frame과 middle frame은 동의어로 사용된다.  


이 방법은 여러 번 반복해서 interpolation을 적용하면 안정화 효과를 높일 수 있다. 그러한 방법을 구현하는 가장 간단한 방법은 단순히 deep frame interpolation architecture를 고안하는 것이다. Fig. 3 (b)에서 볼 수 있듯이, 두 프레임이 주어지면, bidirectional optical flow을 통해 서로 _반절씩_ (×0.5로 표시됨) warping 된다 (PWC-Net [Sun et al. 2018]).  
> they are warped 'toward' each other _halfway_ (denoted as ‘×0.5’) via bidirectional optical flow (PWC-NET).  

좀 더 구체적으로 말하면, ![equ](https://latex.codecogs.com/gif.latex?f_{i-1})은 ![equ](https://latex.codecogs.com/gif.latex?f_{i+1})의 반절 (halfway)로 warping 되는 반면, ![equ](https://latex.codecogs.com/gif.latex?f_{i+1}) 또한 ![equ](https://latex.codecogs.com/gif.latex?f_{i-1})의 반절 (halfway)로 warping 되어서 warped frames ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{-})와 ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{+})를 생성한다. 즉, ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{-})와 ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{+})는 ![equ](https://latex.codecogs.com/gif.latex?f_{i-1})와 ![equ](https://latex.codecogs.com/gif.latex?f_{i+1})에서 각각 발생하는 중간 지점을 나타낸다. 그런 다음, 중간 지점 프레임들 (halfway point frames) ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{-})와 ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{+})를 CNN (U-Net architecture)에 입력으로 하여 중간 프레임 (middle frame) ![equ](http://latex.codecogs.com/svg.latex?f_{int})를 생성한다. U-Net module은 다양한 스케일의 정보가 어떻게 결합되어야 하는지를 배울 수 있으며, global low-resolution information으로 local high-resolution을 예측할 수 있게 한다. warped images는 holes or unseen regions을 포함할 수 있으므로 서로 보완을 위해 ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{-})와 ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{+}) 둘 다 사용하여 CNN을 학습한다.  


위에서 설명한 deep frame interpolationd 방법은 Fig. 4와 같이 여러 번 반복하면 blur가 누적된다. 이는 여러 번 반복을 통해 미세한 디테일에 대한 정보가 손실되기 때문이다. blur accumulation을 방지하기 위해 ![equ](http://latex.codecogs.com/svg.latex?f_{int}) 쪽으로 warping된 original frame ![equ](http://latex.codecogs.com/svg.latex?f_{i})와 ![equ](http://latex.codecogs.com/svg.latex?f_{int})를 함께 다른 CNN (ResNet architecture)의 입력으로 하여 final middle frame ![equ](http://latex.codecogs.com/svg.latex?\hat{f}_{i})을 생성한다. original frame ![equ](http://latex.codecogs.com/svg.latex?f_{i})는 모든 iteration에 사용된다. 따라서 여러 번 반복해도 original frame에 미세한 detail이 포함되어 있기 때문에 resampling error가 발생하지 않는다. ResNet 구조는 residual learning mechanism을 통해 세부적인 디테일에서 에러를 최소화하는 데 매우 적합하다.  
요약하자면, frame interpolation은 CNN에 제공된 두 프레임을 서로 반쯤 warping 하고 CNN에 입력으로 넣어 ‘intermediate frame’ ![equ](http://latex.codecogs.com/svg.latex?f_{int})를 생성한다. 그리고 나서, ![equ](http://latex.codecogs.com/svg.latex?f_{int})는 original frame ![equ](http://latex.codecogs.com/svg.latex?f_{i})이 warping 된 것을 참고하여 다른 CNN에 ![equ](http://latex.codecogs.com/svg.latex?f_{int})와 함께 입력으로 하여 최종적으로 interpolated frame ![equ](http://latex.codecogs.com/svg.latex?\hat{f}_{i})을 생성한다.

![Fig3](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig3.png)
![Fig4](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig4.png)


### 3.1 Unsupervised learning framework
이 접근방식의 주요한 장점은 unsupervised learning을 통한 video stabilization을 해결하기 위해 deep learning과 frame interpolation을 이용한다는 것이다.

#### 3.1.1 Training scheme
제안된 프레임워크의 목적은 error accumulation 없이 중간 프레임을 생성하는 것이다. 따라서 training scheme의 목표는 그러한 interpolation quality를 산출할 수 있도록 프레임워크를 적절하게 training 하는 것이다. training scheme을 이해하려면 먼저 test scheme을 이해해야 한다. 위에서 설명한 것처럼, 실제 interpolation은 두 프레임을 서로 반쯤 warping 하고 U-Net 구조를 통해 입력으로 넣어 ![equ](http://latex.codecogs.com/svg.latex?f_{int})를 생성함으로써 구현된다. error나 blurring을 방지하기 위해 original frame ![equ](http://latex.codecogs.com/svg.latex?f_{i})을 ![equ](http://latex.codecogs.com/svg.latex?f_{int}) 쪽으로 warping 해서 ResNet 구조를 통해 입력으로 넣어 ![equ](http://latex.codecogs.com/svg.latex?\hat{f}_{i})을 생성한다. 이 모델을 학습할 때 문제가 발생한다. 즉, GT middle frame이 존재하지 않는다. 인접한 프레임 ![equ](http://latex.codecogs.com/svg.latex?f_{i-1})와 ![equ](http://latex.codecogs.com/svg.latex?f_{i+1}) 사이의 중간 지점이 되는 것을 보장하지 않기 때문에 단순히 ![equ](http://latex.codecogs.com/svg.latex?f_{i})를 GT로 사용할 수 없다. 따라서, ![equ](http://latex.codecogs.com/svg.latex?\hat{f}_{i})은 loss를 비교하고 계산할 수 있는 근거가 없다.  


이 시점에서, original frame ![equ](http://latex.codecogs.com/svg.latex?f_{i})의 공간적으로 translated version인 pseudo-GT frame ![equ](http://latex.codecogs.com/svg.latex?f_{s})를 정의한다. Translation은 small random scale (frame width의 최대 1/8)로 임의 방향으로 수행된다. 학습은 인접한 프레임의 ![equ](http://latex.codecogs.com/svg.latex?f_{i-1})과 ![equ](http://latex.codecogs.com/svg.latex?f_{i+1})을 ![equ](http://latex.codecogs.com/svg.latex?f_{s}) 방향으로 warping하고 ![equ](http://latex.codecogs.com/svg.latex?f_{s})를 _reconstruct_ 하는 것을 목표로 수행된다. 이러한 방법으로 U-Net은 두 개의 warped frames ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{-})와 ![equ](http://latex.codecogs.com/svg.latex?f_{w}^{+})으로 ![equ](http://latex.codecogs.com/svg.latex?f_{s})를 reconstruct 하는 방법을 배우며, ResNet은 warped original frame ![equ](http://latex.codecogs.com/svg.latex?f_{i})으로 동일한 작업을 수행한다. 이러한 training scheme은 testing scheme에 따라 일반화 (generalize) 되며, _virtual middle frame_을 reconstructing 하는 것으로 볼 수 있다. training scheme의 개요는 Fig. 3 (a)에 나타나 있다.




#### 3.1.2 Testing scheme  
일단 training scheme이 pseudo-GT ![equ](http://latex.codecogs.com/svg.latex?f_{s})를 reconstructing 함으로써 모델을 적절하게 학습시키면, actual frame interpolation을 test scheme에 적용할 수 있다. 인접 프레임 ![equ](http://latex.codecogs.com/svg.latex?f_{i-1})와 ![equ](http://latex.codecogs.com/svg.latex?f_{i+1})은 Fig. 3 (b)와 같이 서로를 향해 0.5 비율로 반쯤 warping 된다. frame interpolation 작업에는 연속 프레임을 반절씩 warping 하거나 중간 프레임을 에측하는 방법을 배우는 기술이 사용되었다 ([Meyer et al. 2015; Niklaus and Liu 2018; Niklaus et al. 2017a,b). 실제로 비디오 시퀀스를가 주어지면 연속 프레임 3개 (![equ](http://latex.codecogs.com/svg.latex?f_{i-1}), ![equ](http://latex.codecogs.com/svg.latex?f_{i}), ![equ](http://latex.codecogs.com/svg.latex?f_{i+1}))를 프레임워크 입력으로 사용하여 stabilized frame outputs을 생성하고 첫 번째 프레임과 마지막 프레임은 그대로 유지한다. 이미 interpolated frames에 대해 반복적으로 방법을 적용하여 생성된 비디오 프레임을 더욱 stabilize 하는 옵션을 제공한다.  


Iterative frame interpolation으로 시각적 안정성이 강화된다. Fig. 5에서 볼 수 있듯이, ![equ](http://latex.codecogs.com/svg.latex?\hat{f}_{i}^{2})는 두 번의 반복을 거쳤기 때문에, 공간 방향 (spatial orientation)은 ![equ](http://latex.codecogs.com/svg.latex?f_{i-2})에서 ![equ](http://latex.codecogs.com/svg.latex?f_{i+2})까지 영향을 받는 반면, ![equ](http://latex.codecogs.com/svg.latex?\hat{f}_{i}^{1})을 생성하는 한 번 반복은 ![equ](http://latex.codecogs.com/svg.latex?f_{i-1})와 ![equ](http://latex.codecogs.com/svg.latex?f_{i+1})에만 영향을 받는다. 따라서, Fig. 6과 같이 반복 횟수가 많을수록 더욱 global stabilization 된다. 여기서, 안정성을 조정하기 위한 또 다른 파라미터, 즉 interpolation에 사용할 프레임을 수정하는 skip parameter를 제공한다. 예를 들어, default interpolation은 ![equ](http://latex.codecogs.com/svg.latex?f_{i-1})와 ![equ](http://latex.codecogs.com/svg.latex?f_{i+1})을 인접 프레임 (skip = 1)으로 설정하년 반면, skip parameter를 2로 설정하면 ![equ](http://latex.codecogs.com/svg.latex?f_{i-2})와 ![equ](http://latex.codecogs.com/svg.latex?f_{i+2})를 입력으로 사용한다. 인접 프레임 (e.g., 첫 번째 또는 마지막 프레임에 가까움)을 건너 뛰지 않은 세 프레임의 경우, 더 작은 skip parameter가 할당된다.

![Fig5](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig5.png)
![Fig6](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig6.png)


#### 3.1.3 Loss functions  


![Fig7](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig7.png)
![Fig8](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig8.png)


### 3.2 Implementation
#### 3.2.1 Training settings
#### 3.2.2 Testing settings


## 4 Experiments

![Fig9](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig9.png)


### 4.1 Quantitative evaluation

**Cropping ratio**  
**Distortion value**  
**Stability score**  

#### 4.1.1 Quantitative results

![Fig10](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig10.png)


### 4.2 Visual comparison

![Fig11](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig11.png)
![Fig12](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig12.png)


### 4.3 User study

![Fig13](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig13.png)


![Fig14](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig14.png)
![Fig15](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig15.png)

## 5 Limitations & Discussion


![Fig16](https://github.com/soraennon/VideoStabilization/blob/master/DIFRINT/figure/Fig16.png)


## 6 Conclusion

