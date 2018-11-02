628p ~

# 요약

일정 등록을 위한 대화 시스템 개발

대화를 task라 불리는 여러 종류의 소규모 목적 대화로 분류한 뒤, 분류된 목적 task를 위해 Memory Network 개발

---

# 서론

문장을 띄어쓰기 및 Word Piece Model 로 나누고, Bag of Word 기법으로 벡터 형태로 변환

Dynamic Memory Network 또는 End-To-End Memory Networks 사용

---

# End-to-End Memory Network

여기서의 '문장'은 학습 데이터에서의 시스템의 답변들. 즉 이 중에서 필요한 유사답변 뽑아서 task 수행하고 응답하는 것

input

문장과 질문의 단어 embedding 모두 더해서 memory vector 각각 m\_i, u 구함

softmax로 매칭 정도 p\_i 계산

output

p와 문장 embedding vector 곱한 뒤 모두 더해서 output vector o 구함

generating the prediction

---

# Dynamic Memory Network

Question, Input, Episodic Memory, Answer 모듈로 구성

여기서의 사실 문장은 기계와 인간의 대화 기록

- input: 사실 문장 hidden state
- question: 질문 문장 hidden state
- episodic memory: 질문과 응답을 구성하는 개념과 사실들에 대한 지식 저장. 질문과 관련 있는 입력 사실 문장의 hidden state를 에피소드라 하고 이를 메모리에 저장한다
- answer: question 과 episodic memory의 결과로부터 RNN 구조로 정답 예측