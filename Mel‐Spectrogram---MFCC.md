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


