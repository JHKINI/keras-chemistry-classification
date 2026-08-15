# keras-chemistry-classification
# Keras를 활용한 화합물 특징 기반 분류

## 1. 프로젝트 소개

화합물의 간단한 화학적 특징을 수치화하고, Keras 신경망을 이용하여
화합물을 4가지 계열로 분류하는 미니 프로젝트입니다.

이번 프로젝트의 목적은 실제 화학물질 분류 시스템을 개발하는 것이 아니라,
Keras의 기본적인 모델 구성부터 학습, 평가, 예측까지의 과정을 직접 경험하는 것입니다.

### 분류 대상

- Alcohol (알코올)
- Ketone (케톤)
- Aldehyde (알데히드)
- Alkene (알켄)

---

## 2. 사용 기술

- Python
- TensorFlow 2.20.0
- Keras 3.13.2
- NumPy
- Pandas
- Scikit-learn
- Google Colab

---

## 3. 입력 데이터

화합물을 다음과 같은 9개의 특징으로 표현했습니다.

| Feature | 설명 |
|---|---|
| carbon | 탄소 원자 수 |
| hydrogen | 수소 원자 수 |
| oxygen | 산소 원자 수 |
| nitrogen | 질소 원자 수 |
| double_bond | 이중결합 수 |
| triple_bond | 삼중결합 수 |
| OH | OH 존재 여부 |
| carbonyl | 카보닐기 존재 여부 |
| terminal_carbonyl | 말단 카보닐기 여부 |

각 화합물의 특징은 수치 데이터로 변환하여 Keras 모델의 입력으로 사용했습니다.

---

## 4. 데이터 구성

교육용 실습을 위해 간단한 화합물 데이터를 직접 구성했습니다.

- 총 데이터: 16개
- Alcohol: 4개
- Ketone: 4개
- Aldehyde: 4개
- Alkene: 4개

데이터는 다음과 같이 학습/테스트 데이터로 분리했습니다.

- 학습 데이터: 12개
- 테스트 데이터: 4개

> 본 프로젝트의 데이터는 Keras 활용을 위한 교육용 소규모 데이터셋이며,
> 실제 화학물질 분류 성능을 평가하기 위한 데이터셋은 아닙니다.

---

## 5. 모델 구조

Keras의 `Sequential` API를 사용하여 간단한 다층 신경망을 구성했습니다.

```text
입력 특징 9개
      ↓
Dense(16, activation="relu")
      ↓
Dense(8, activation="relu")
      ↓
Dense(4, activation="softmax")
      ↓
4개 화합물 계열 분류
