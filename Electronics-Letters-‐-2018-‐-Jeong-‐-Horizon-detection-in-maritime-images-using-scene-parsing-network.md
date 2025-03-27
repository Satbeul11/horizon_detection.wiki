Welcome to the horizon_detection_paperreview wiki!

Parsing network를 이용한 수평선 검출.

PSPN
Pyramid Scene Parsing Network
semantic Segmentation algorithm . 의미 단위로 픽셀단위 나눈것.

PSPNet은 FCN(pixel prediction framework)와 ResNet(deeply supervised loss)를 baseline으로 둔다.

**FCN은 global scene을 활용하지 못해 complex scene parsing 에서 잘 동작하지 않음.
가장 기본적인 Convolution/**Transpose Covolution을 사용함.

**FCN(Fully convolution networks)
계층적 특징을 생성하는 기존 합성곱 네트워크를 개선한 모델.
단독으로 학습되어 의미론적 세분화 성능을 높임.
현대 분류 네트워크(AlexNet, VGG net, GoogleNet)을 완전 합성곱 네트워크로 변환


PSPN은 **Dilated Convolution을 사용.(2017년 발표)
Dilated convolution은 real-time segmentation 분야에서 사용.
더 넓은 시야 필요, conv나 큰 kernel을 사용할 여유가 없는 경우에 사용.

**Dilated Convolution(확장 합성곱)
커널 내부의 간격을 늘리는 방법. 간격은 dilation rate.
입력 이미지 중간 중간 부분을 건너 띄어서 인식하는 방법.
더 넓은 수용영역을 가짐(Receptive field)
Global한 context
![image](https://github.com/user-attachments/assets/64a7dc86-cff4-4443-a1fe-0429b5a90204)



+ Seperable Covolution(분리 합성곱)
컨볼루션 연산을 두 단계로 분리하여 수행하는 기술.
모델 경량화, 연산 효율성 향상.
![image](https://github.com/user-attachments/assets/6154ba8a-2d1d-42ad-998b-d630516275d4)

Resnet(2015년 ILSVRC에서 우승)
original 논문명 "Deep Residual Learning for Image Recognition"
층이 엄청 깊어졌음, 이전 대회에 모델들에 비해서.
무조건 층이 깊다고 좋은건 아님.

ResNet(Residual neural network)의 핵심은 Residual Block을 제안.
![image](https://github.com/user-attachments/assets/8884e259-8055-4d05-a999-e56782d6037e)

기존 망과의 차이는 입력값을 출력값에 더해줄 수 있도록 지름길(shortcut)을 하나 추가.

plain layer의 경우
기존 y가 x를 통해서 학습된다

Residual Block의 경우
y=f(x)+x이다.
여기서의 y는 x가 그대로 보존되므로, 기존에 학습한 정보를 보존하고, 거기에 추가적으로 학습하는 정보를 의미하게 된다.

![image](https://github.com/user-attachments/assets/20fb5618-5d1b-4975-8084-5bb73331a318)


- Pyramid Scene Parsing Network

Several common issues for complex-scene parsing

FCN method vs Pyramid pooling module
FCN method의 단점

1. Mismatched Relationship
물위에 있는 거를 보트가 아니라, 자동차로 잘못인식
contextual 한 정보의 부족.

2. Confusion Categories
ADE20K dataset에는 헷갈릴만한 class의 쌍이 많다.
field and earth
mountain and hill
wall, house, building and skyscraper

3. Inconspicuous classes
sub-regions를 설정, global contextual information을 사용하면, 눈에 잘 띄지 않는 object/stuff도 잘 찾을 수 있을것이다.

- Pyramid Pooling Module
딥러닝에서는 receptive field의 크기가 우리가 얼마나 많은 context information을 사용할 수 있는지를 대략적으로 알려준다.

* receptive field:수용영역, CNN(Convolution neural network)에서 출력 레이어의 뉴런 하나에 영향을 미치는 입력 뉴런들의 공간크기. 즉, 각 뉴런이 보고 처리하는 입력이미지의 영역.
필터크기 뿐아니라, stride가 커질수록 receptive field가 커짐.

strides = 보폭, 필터가 얼마나 움직이는지. conv이후 몇칸 움직여서 다시 conv하는지.

다양한 카테고리를 구별할 수 있게 도와주는 sub-region context를 포함한다.
hierarchical global prior을 통해 각 다른 scale과 sub-region에 따른 정보를 포함할 수 있다.

[PSPNet의 전체적 구조]
![image](https://github.com/user-attachments/assets/9f5e9251-3620-4cae-a32e-788a063e5f45)

Pre-trained ResNet
Dilated convolution 사용
input image > feature map 생성 > pyramid pooling module로 전달
feature map의 output size는 input image의 1/8이 됨

![image](https://github.com/user-attachments/assets/468adc56-b20a-4f84-a528-3139165a5d64)

Pyramid pooling module
Global scene prior로서 여러 level에서의 context 정보 추출
![image](https://github.com/user-attachments/assets/30f5c22d-a8fb-496c-bd9c-8c1661726b14)


----

논문 본문

