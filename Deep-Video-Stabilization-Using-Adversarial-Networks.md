# [Deep Video Stabilization Using Adversarial Networks](https://onlinelibrary.wiley.com/doi/full/10.1111/cgf.13566)
`Xu et al. "Deep video stabilization using adversarial networks." Computer Graphics Forum. Vol. 37. No. 7. 2018.`

## Abstract
지난 수십 년동안 2D, 2.5D, 3D camera path의 smoothing 기반으로 한 다양한 video stabilization이 제안되었지만 이를 해결할 수 있는 딥러닝 방법은 거의 없었다.
camera path를 명시적으로 예측하고 매끄럽게 만드는 대신, stabilization transformation을 배우기 위한 새로운 online deep learning framework을 제안한다.
이 네트워크는 sptial transformer가 서로 다른 레이어에 embedding 되어있는 generative network로 구성되어있으며, 적절한 affine transformation을 계산하여 unstable frame에 대해 stable frame을 생성한다.
 또한 비디오 한 장에 대한 안정성을 결정하기 위해 적성 네트워크를 도입한다. 네트워크는 안정적이고 안정적이지 않은 비디오 쌍을 사용하여 직접 교육된다. 실험 결과 이 방식은 전통적인 방법과 비슷한 결과를 낼 수 있으며, 더욱이 노이즈가 심한 비디오나 다중노출 등 전통적인 방법이 실패한 저품질의 도전적인 불안정한 비디오를 다룰 수 있다는 것을 알 수 있다. 이 방식은 기존 방식보다 훨씬 빠른 속도로 실시간으로 실행된다.

## Introduction
