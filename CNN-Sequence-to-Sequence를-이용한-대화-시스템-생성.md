183p ~

# 요약

기존 seq2seq: RNN 혹은 변형 네트워크에 데이터 입력 -> 입력 완료 후 은닉 층의 embedding에 기반해 출력열 생성

CNN seq2seq 제안함

---

# 제안 방법

CNN-DCNN의 loss 수정

convolutional neural network를 encoder로, deconvolutional neural network를 decoder로 사용

(논문 그림 깨져서 안 보임. 수업 시간 autoencoder 생각하면 될 것 같음!)

참고: http://aclweb.org/anthology/W18-3507

---

# 실험

데이터셋은 이전 연구의 자체 데이터셋인 것으로 보임

BLEU score 비교: 정답 출력 발화와 모델 출력 간의 n-gram 비교