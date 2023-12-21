# 논문 리뷰

- 하드웨어 한계로 간단하게 만든 DeepSpeech 를 진화시킴

## 0. **DeepSpeech2**

**1. 특징**
- 최신 자동음성인식 (ASR) 파이프라인을 사용하여, 딥러닝을 이용해 대부분의 모듈을 단일모델로 대체
- 인간이 처리하는 음성인식 context의 전체 범위를 다루는 ‘단일 ASR 시스템’
    - 인간은 전사작업에 대한 교육 없이 환경, 억양, 소음의 변화에도 전사작업이 가능하다 → 단일 엔진이 유사한 능력을 학습해야 한다.
- 인간 작업자의 전사와 경쟁할 수 있는 수준으로 끌어올림.
- 음성인식 모델 아키텍처, 대규모 레이블이 지정된 교육 Data Set, 계산 규모에 집중하여 성능 향상
- 고려사항
    - CTC(Connectionist Temporal Classification) 손실함수 : 훈련된 신경망을 사용한 실험설명
    - RNN에 적용된 배치 정규화 특정 인스턴스의 영향
    - 반복연결, 합성곱 필터, 비선형 등으로 구성된 네트워크
    - 기존 연구보다 더 나은 예측 생성 네트워크
    - 정확도에 중요 손실 없는 반복 모델의 인스턴스

**2. 이점** 
- 음성인식에 유리한 아키텍쳐
    - 엔드투엔드 딥러닝 접근방식을 사용 ⇒ 소음환경, 악센트, 타 언어가 포함된 다양한 음성 처리 기법
- 대규모 학습 데이터 적용
    - 고성능 컴퓨팅 기법 HPC 기술 → 이전보다 속도 향상 (약 7배)
    - 데이터센터 내 GPU를 사용한 Batch Dispatch 기술 → 대규모 사용자, 저렴한 배포
- 효율적 학습
    - CTC Loss 구현 (= 입력 프레임에 레이블을 달아놓지 않아도 음성인식 모델을 학습)
    - 인간 작업자의 전사와 경쟁할 수 있는 수준으로 끌어올림.

## 1. **Architecture**

![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/a14d279e-bb96-48b3-8a12-c5ff439a6df0)

**1. 특징**
- 기존 Deep Speech와 유사한 아키텍쳐 → 더 깊은 계층을 쌓음 (대량 데이터 학습)
    - 양방향 순환 레이어와 컨볼루션 레이어를 호함하는 최대 11개의 레이어로 구성된 아키텍쳐 탐색
    - 최대 11개의 계층을 가지는 architecture 사용 (recurrent layer, convolutional layer…)
- 고 연산량의 리스크를 해결 → 최적화, 연산
    - 최적화 → RNN에 대해 Batch Normalization, SortaGrad 사용 → 계산량 3배 감소
- unidirectional recurrent layers 만 사용하면 더 좋은 결과 도출
- 기존 MLP 계층 → CNN 계층 대체 사용 
    - 하나 이상의 Convolutional Layers : Input 데이터인 Spectrogram 내 주요 Feature를 뽑아냄
    - 양방향 RNN(Vanilla or GRU / Uni or Bidirectional) Layers 
    - Batch Normalization : 효과적인 최적화 
    - Fully Connected Layer 
    - CTC Loss Function : Input Audio 문자 예측하기 위해 Train하여 Output 반환.   

### 1.1. **Batch Normalization**

- 효과적인 최적화를 위하여 사용
    - 선형변환과 활성함수 F가 연이어 나타나는 모든 곳(Conv, FC Layer 등)에서 Batch Normalizition 추가.
    - Layer를 더함으로 모델 학습성능은 높일 수 있지만, Train 과정에서의 Risk → 깊은 모델을 더 빨리 학습할 수 있도록 함.
    - 깊은 모델일 수록 Sequence-wise normalization이 효과가 높음.
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/843a4dc8-8c9a-4207-a454-b199c3270ce0)
    
- 다만, single utterance만 들어가는 ASR시스템에서 결과가 좋지 못함
    - 이에 각 뉴런을 normalize 하는 방법 사용(train 동안 뉴런의 평균 저장)

### 1.2. SortaGrad

- 길이가 긴 문장을 학습시키기 위한 truncating backpropagation 을 사용 
    - 긴 term을 이해할 수 있는 성능 제한 발생
        - SortaGrad 사용
        - 역전파 제거

- 문제 요소
    - CTC loss의 경우, 음성 프레임 시퀀스가 길어질 수록 손실과 그래디언트가 커짐.
        - 미니배치별 음성 프레임 시퀀스 길이 일정 하지 않으면, learning rate를 고정해도 역전파 그래디언트의 크기 불균등 발생
    - RNN 아키텍처의 경우, 입력 음성 프레임 시퀀스가 길어질 수록 그래디언트 문제 발생

- 방법 : 어려운 (길이가 긴) 데이터 먼저 학습시킨다.
    - 음성 프레임 길이 순서로 학습데이터를 정렬
    - 첫번째 에폭에서 미니 배치 안 작은 순서에서 긴 순서 대로 배치 후 학습
    - 이후 다시 랜덤학습

- batch norm이 없는 네트워크에서 좋은 결과
    - batch norm을 안하면 덜 안정적이기 때문에

### 1.3 CTC LOSS (연결성 시계열 분류기) 
: 학습 데이터에 클래스 라벨만 순서대로 있고, 각 클래스 위치는 정확히 모르는 unsegmented 시퀀스 데이터 학습을 위해 사용하는 알고리즘
1. 특징
* 시퀀스 분류를 위한 딥러닝 모델 맨 마지막에 손실 및 그래이언트 계산레이어로 구현.
    - Softmax output layer를 가지고 클래스 갯수 L개보다 하나 더 많은 ‘L+1’개의 액티베이션을 갖는다.
        - 예) 한국어 전체 음소수 =42, CTC 확률벡터 시퀀스 차원수 = 43
    - 확률벡터 시퀀스를 입력 → 손실계산 → 그래디엔트 계산 → 역전파 모델 업데이트

- 음성의 길이에 맞게 텍스트 길이를 늘린다.
    - Blank와 실제 Text가 어디에 들어가야 하는 지 알지 못하니 ‘가능한 모든 조합의 합’으로 확률을 표시
        - 예시) 음성길이(S) = 7 , 텍스트(T) = 3 → 모자란 ‘4’를  Blank(”_”)로 채움
    - 즉, CTC를 이용하여 최적 정렬(Alignment)을 찾아내기 위한 가능한 모든 시퀀스를 나열하고 모든 가능한 순서에서 분류 확률을 최대화 할 수 있는 모델을 학습한다.

2. 장단점        
2-1) 장점
- Encoder만 쌓고, 그 위에 CTC loss값만 넣으면 음성인식이 가능
- 어느 정도 정렬 위치를 역산하여 추출할 수 있다.

2-2) 단점
- 추가적인 LM decoding이 없으면 성능이 극적으로 좋아지지 않는다.
 

## 2. **Comparison of simple RNNs and GRUs**

- language 와 speech 에서는 RNN 보단 GRU, LSTM의 성능이 더 좋음
    - LSTM 의 성능이 더 좋지만, 시간이 더걸림
- 하지만 deepspeech 에서는 GRU가 성능을 크게 향상시키지 못함
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/2434f92b-b263-46be-b76f-7a4e5b1073a1)
    
    - 7개의 recurrent layer로 얇기 때문
- simple RNN network 가 좀 더 좋은 성능을 낸다

## 3. **Frequency Convolutions**

- 길고 잡음있는 음성파일을 쓰면 좋지 않을것이라 판단해서
    - Convolution 층 추가
- 2D가 1D 보다 성능 향상 폭이 큼

## 4. Striding

- 훈련 가속화를 위한 방법 → Down sampling
    - 하지만 성능 저하 확인됨
- 세세한 라벨링 ( [th, e, space, ca, t, space, sa, t] ) 을 하여 극복

## 5. **Row Convolution and Unidirectional Models**

- 모든 값이 들어가야하는 Bidirectional RNN 을 대체하기 위해
    - row convolution 이라는 새로운 단 방향 구조 사용
        
        ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/e9b470e0-f7c1-4ea3-93f6-a27dce3a3ee5)
        

## 6. **Dataset Construction**

- 길고 노이즈가 있는 음성 데이터를 위해 새로운 파이프라인 구축 (segmentation and liltering)
- CTC로 훈련된 기존 bidirectional RNN 을 사용해 오디오 프레임에 데이터를 정렬
    - 지연 후 문자 방출을 막는다