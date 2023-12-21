## 1. 음성인식

- 클로바 노트
    - 음성 필기 앱

- 음성 인식(ASR)이란
    - 음성 인식(ASR, STT) → 자연어 이해(NLU) → 음성 합성(TTS)

- End-to-End
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/a16fbe77-c415-4b2f-9e0b-7b514858a6b5)
    

- ASR 신경망 모델
    - 전처리 작업 (발음기호 변환)
    - HMM 알고리즘 같이 사용
    - 학습 복잡
    
- End-to-End ASR 신경망 모델
    - ASR 모델 단점 보완
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/2341bd86-58de-4451-9f23-e27d7e628505)
    
    - 전처리 X
    - 신경망 모델만 사용
    - 한번에 학습
    - 데이터로만 학습 → 사람의 bios 로 인한 성능저하 X

## 2. End-to-End ASR 신경망 모델

- 구조
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/fba3bbbf-ea18-48ca-8885-4e987fa76a13)
    

- 데이터
    - 대량의 양질 Speech-Text Pair data 필요
        - 실제 환경과 동일
        - 특징 동일
        - 정확한 전사
        
- 자기지도 학습
    - 텍스트가 없는 데이터로도 학습 가능 → 대량의 텍스트 데이터 제작 시간 아낄 수 있음
    - 학습 방법 : 일부 오디오를 지우고 지운 오디오 예측
        - Label 이 없어 학습 불안정
            - Warm-up scheduler 사용
            - Voice Activity Detection : speech인 오디오만 사용
        - speech-text pair 를 사용하면 성능 좋아짐

## 3. 언어모델

![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/ca0488ec-0691-436a-b1b3-227e6adf63c7)

- 언어의 의미를 통하게 만들어 정확도 향상
- 텍스트 데이터 만으로도 학습 가능

- 학습 구조
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/12f4d951-c19e-49d4-b422-0185406a577d)
    
    - Autoregressive : 이전 텍스트 활용해서 예측
    - Bidirectional : 전 후의 텍스트 활용해서 예측
    
- Beam Search with LM
    - LM을 활용하면 문맥상 오류가 줄어든다

## 4. 부가 기술

- Keyword Boosting
    - 사전에 주요단어 리스트 받아서 주변 단어에 어울리는 단어에 점수 가중
        
        ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/8717ccbc-4c18-4373-9c5b-ccdfe896a299)
        

- Post-Processing
    - 가독성 향상을 위한 후처리
        - Punctuation
        - Truecasing (Capitalization)
        - Disfluency Removal

- Parallel Decoding
    
    ![image](https://github.com/GoX2Maker/ConnectsLab_Speech/assets/132239072/e687aed3-1834-4c9e-a454-a651603d7aaa)
    
- Time Alignments
    - 단어별 시간 정보 → 자막에 활용 → 신뢰도 제공