목표: 효율적인 word representation 방법

1. lexical link + higher-level semantic links
2. simple architecture

---

# Answer Sentence Selection with CNNs

question q, candidate answer passage a

answer selection은 f(q, a) 학습하는 것. output은 0 ~ 1의 확률. 여러 a 중 정답 a의 output이 가장 크면 잘 학습한 것

CNN 적용한 부분:

1. question의 카테고리 분류
2. question의 focus word 파악
3. question, answer의 representation 만듦

## Sentence Matrix Encoding

padding은 zero vector로 채우고 sentence word들의 embedding stack해서 sentence matrix 만듦

## Question Analysis Networks

Question category network: 질문의 유형 분류 (대답 유형이 숫자/지역/사람/약자 등등)

- 여러 width의 filter 쓰는 convolutional layer
- pooling
- concatenate
- MLP layer
- output: 가능한 카테고리들의 확률

Question focus network: 질문에서 중요한 부분 찾음

- 일정한 filter로 convolutional layer. input - output resolution 동일하게
- stack convolutions
- MLP layer
- softmax
- output: 각 sentence token의 확률 분포

이런 classifier들은 별도로 데이터 구해서 따로 학습시켰음

## Answer Sentence Selection Network

S&M:

- question, answer를 embedding 후 각각 conv-pool layer 쌓음
- (bilinear transformation으로 similarity value 생성)
- question과 answer의 representation (+ similarity value + additional features)
- hidden layer + non-linearity
- softmax

Figure 1의 additional features와 similarity matching은 성능 향상에 쓸모없어서 빼버림

## Our QA Network with Semantic Overlap

S&M model에 추가한 것:

- semantic overlap vector: 각 word의 representation은 embedding + overlap + semantic overlap vector (w so)

    s 차원의 semantic overlap vector w so

    w so는 (question category 개수)+1개의 값을 assume할 수 있도록 embedding 됨

    embedding W so를 lookup해서 얻음

    계산 방법: 각 question마다 question analysis CNN의 결과 얻음

    1. question focus 없으면 0, question focus 있으면 category 값 넣음
    2. question focus 없고 named entity 아니면 0. 그 외에는 category 값 넣음

(2는 데이터셋에 미리 annotated 되어있던지 자체 NER 도구 썼던지 했던 것 같으므로, 우리는 1을 따라야 할 것)

    word embedding과 semantic overlap vector는 모델에서 학습됨

---

# Discussion

semantic overlap vector가 question과 answer 연결하는데 기여했음

단순하고 빠른 모델로 좋은 성과 나옴 (state of the art는 아니지만 더 복잡하고 오래 걸리는 모델들을 이겼음)

적은 데이터로 Question analysis 학습한 뒤 큰 데이터에 적용 가능했음

CNN 대신 RNN도 써봤는데 overfitting이 심해서 섬세한 regularization을 요구함. 결과가 더 안 좋았음

future work로 end-to-end 구조로 만들 것