# 논문 리뷰

- 하드웨어 한계로 간단하게 만든 DeepSpeech 를 진화시킴

## 1. Architecture

![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/a14d279e-bb96-48b3-8a12-c5ff439a6df0)
1. 기존 Deep Speech와 유사한 아키텍쳐 → 더 깊은 계층을 쌓음 (대량 데이터 학습)
 - 양방향 순환 레이어와 컨볼루션 레이어를 호함하는 최대 11개의 레이어로 구성된 아키텍쳐 탐색
 - 최대 11개의 계층을 가지는 architecture 사용 (recurrent layer, convolutional layer…)
2. 고 연산량의 리스크를 해결 → 최적화, 연산
 - 최적화 → RNN에 대해 Batch Normalization, SortaGrad 사용 → 계산량 3배 감소
3. unidirectional recurrent layers 만 사용하면 더 좋은 결과 도출
4. 기존 MLP 계층 → CNN 계층 대체 사용 
 1) 하나 이상의 Convolutional Layers : Input 데이터인 Spectrogram 내 주요 Feature를 뽑아냄
 2) 양방향 RNN(Vanilla or GRU / Uni or Bidirectional) Layers 
 3) Batch Normalization : 효과적인 최적화 
 4) Fully Connected Layer 
 5) CTC Loss Function : Input Audio 문자 예측하기 위해 Train하여 Output 반환.   
### 1.1. Batch Normalization

- RNN 에서 깊은 모델일수록 sequence-wise normalization이 효과 좋음
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/843a4dc8-8c9a-4207-a454-b199c3270ce0)
    
- 하지만 ASR 에서는 결과 안좋음
    - 그래서 각 뉴런을 normalize 하는 방법 사용(train 동안 뉴런의 평균 저장)

### 1.2. SortaGrad

- 긴 문장을 학습시키기 위한 truncating backpropagation 을 사용하기엔
    - 긴 term을 이해할 수 있는 성능 제한
    - SortaGrad 사용

- batch norm이 없는 네트워크에서 좋은 결과
    - batch norm을 안하면 덜 안정적이기 때문에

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