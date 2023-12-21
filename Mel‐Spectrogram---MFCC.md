# Mel-Spectrogram / MFCC

# 1. MFCC (Mel-Frequency Cepstral Coefficient)

- MFCC란?
    - ‘음성 데이터’를 ‘특징 벡터(Feature)’화 하는 algorithm
    - Machin Learning에서 어떠한 data를 vectorization할 수 있다 == **Learnable**!!

- MFCC Feature with librosa

    - librosa를 이용해 간단하게 MFCC Feature 추출.
    - SAMPLE_RATE는 음성데이터의 형식에 따라 다름
        ( Ex MP4 : 44100, PCM, WAV 16000 etc.. )
    - parameter를 어떻게 설정하느냐에 따라 추출되는 feature도 바뀜.

# 2. Mel Scale

## Mel 
사람의 달팽이관을 모티브로 따온 값.

    - 달팽이관의 각 부분은 각기 다른 진동수(주파수)를 감지 → 이를 기반으로 소리를 인식
    - 주파수가 낮은 대역에서는 주파수의 변화를 잘 감지
    - 주파수가 높은 대역에서는 주파수의 변화를 잘 감지하지 못함.
    - 저주파를 감지하는 부분은 굵지만, 고주파를 감지하는 부분은 얇기 때문.    
        → 이러한 특성에 맞춰서 음성 데이터에서 feature extraction을 해 주는 것이 **Mel-Scale**

# 3. MFCC
    - MFCC 추출과정을 설명한 블록 다이어그램
    - Pre-emphasis, Sampling and Windowing, FFT, Mel Filter Bank, Discrete Cosine Transform의 순서대로 진행됨.

## Pre-Emphasis

    - High-pass Filter
    - 사람이 발성할 때, 몸의 구조 때문에 실제로 낸 소리에서 고주파 성분이 줄어든 상태로 소리가 나옴.
        → 가장 먼저 줄어든 고주파 성분을 변조가 강하게 걸리도록 High-pass Filter를 적용.

### 2.2.1. character 합치기

- hhelllllo → hello
    - 합쳐도 되는 hhh는 상관 없지만 lll의 경우 문제가 생김
    - 합쳐도 되는 character와 합치지 말아야 하는 character 구분 필요
        
        ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/a51ed40a-5cb9-4329-ba31-af5112164140)
        

### 2.2.2. blank

- blank(’-’)를 도입해 같은 character가 연속되는 경우 다룰 수 있게 함
    - apple → ap-ple
    - hello → hel-lo
    - ap—ple 처럼 blank가 1개이상 들어갈 수 있음
- 예시
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/fbe2e9bd-662a-42d4-89eb-8a36651ca6c9)
    
    - target이 ‘a’ 라면 Prediction이 ‘a’되는 확률 합이 최대가 되도록 optimization
    - 이를 위해 dynamic programming 기법 사용

## 3. 작동 방식

- dynamic programming을 통해 character에 맞는 경로가 생성될 확률 출력
- 다음과 같이 다양한 경로 모두가 이동규칙이 준수된 경로
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/93f853a4-55d1-4f92-94d8-1f7e95e38bde)
    
- 예시 (egg)
    - 표의 (1,1) or (2,1) → (5,6) or (5,7) 로 가는 이동규칙을 준수하면 egg 출력
        
        ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/9db7c854-0625-4138-a246-930cfb126e46)
        
    - 다음과 맞는 경로의 확률을 구하고 합산 → log 씌우기
        
        ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/ea47bad9-63b2-4f6e-acb4-32bee0d4a53d)
        
        - CTC Loss = log(0.001054) = 6.854927
    

    💡 CTC Loss
    > - log('맞는 경로의 합산확률')
