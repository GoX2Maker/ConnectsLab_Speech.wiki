## 1) whisper

- 참고 링크
  > - 논문   
  >   [whisper 논문](https://cdn.openai.com/papers/whisper.pdf)
  > - 논문 리뷰   
  >   [Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://kimjy99.github.io/%EB%85%BC%EB%AC%B8%EB%A6%AC%EB%B7%B0/whisper/)   
  >   [[openAI] Whisper 논문 리뷰](https://velog.io/@nothh/openAI-Whisper-%EB%85%BC%EB%AC%B8-%EB%A6%AC%EB%B7%B0)
        

### 1. Abstract

1. 연구 목적 : 음성 처리 시스템이 오디오 전사를 예측하기 위한 연구 논문
2. 규모 : 680,000 시간의 다국어, 다작업 학습으로 훈련된 모델
3. 성능
    - fine-tuning 없이도 zero-shot setting(학습과정에서 배우지 않은 작업 수행)에 작동
    - 정확도는 인간에 근접
    

### 2. Introduction

### 2-1) wav2vec

- 장점
    - unsupervised pre-training 기술이 음성 인식을 주도했다.
    - 이 기술은 라벨 없는 데이터로 학습이 가능
        
        → 기존 기술보다 더욱 많은 대규모 데이터를 활용 가능하다
        
    - fine-tuning 의 경우, 적은 데이터에서 효과적임
- 단점
    - fine-tuning 필수
        - 이유 : unsupervised training → mapping 과정에서 사용되는 디코더 부족
        - 숙련된 전문가 필요
        - fine-tuning 에 사용한 데이터 셋이 아니라면 오차 발생 가능성이 높음

### 2-2) 약점 극복 방안 탐색

- supervised training
    - 높은 견고성
    - hold-out 데이터셋에 효과적
    - [SpeechStew](https://arxiv.org/abs/2104.02133) : 7개의 데이터셋을 혼합시킴, 하지만 데이터의 총량은 unsupervised 에 비해 턱없이 적다

- 더 큰 데이터셋 활용
    - [GigaSpeech](https://arxiv.org/abs/2106.06909)와 [The People’s Speech](https://arxiv.org/abs/2111.09344) : 정교한 자동화 파이프라인을 사용해 음성 데이터 확장
    - 품질 대신 데이터량을 늘리는 방법은 효과적일 수 있음
    - CV 분야에서 supervised 와 더 큰 데이터셋으로 안정성과 일반화를 향상시킴

### 2-3) whisper

- 유용성과 안정성에 대한 약점을 극복하기 위해 fine-tuning 없이도 신뢰성 있는 모델을 목표로 함
- weekly-supervised 음성 인식 사용
- 680,000 시간의 데이터셋 활용
- 다국어 활용, 멀티태스킹 기능으로의 확장에 중점을 둔다.

### 3. Conclusion

- 크고 다양한 supervised 데이터셋으로 훈련, zero-shot transfer 에 중점을 뒀다.
    - 음성 인식 시스템의 안정성을 향상 시킴

### 4. 요약

1. wav2vec 의 unsupervised 학습으로 인해 안정성과 유용성에 약점이 있음
    - 학습 데이터 이외에서 문제 발생
2. 이 단점을 극복하기 위해 supervised 학습을 선택
    - supervised 학습의 단점인 적은 데이터셋은 품질을 낮추는 대신 데이터량을 늘려 해결
3. fine-tuning 없이도 신뢰성있는 모델인 whisper 제작 성공