# MLP vs CNN — MNIST 손글씨 분류 비교 (학교 프로젝트)

MNIST 손글씨 숫자 분류를 **MLP(다층 퍼셉트론)** 와 **CNN(합성곱 신경망)** 으로 각각 학습해 정확도와 학습 시간을 비교하고,
학습률·학습 횟수를 바꿔 **과적합 / 오버슈팅 / 과소적합**이 그래프에서 어떻게 보이는지 확인했습니다.

- 언어/프레임워크: Python, TensorFlow(Keras), Matplotlib
- Claude AI는 github 정리에만 사용, 코드 작성에는 미사용함.

```
Scripts/
  MLP.py          # Flatten → Dense(128) → Dense(10)
  Cnn_1.py        # Conv 3층 + MaxPool → Dense(64) → Dropout(0.5) → Dense(10)
  import_cv2.py   # OpenCV로 CNN 층별 특징 맵을 보는 시각화 도구 (TensorFlow 1.x 문법)
result/
  MLP/  CNN/      # 정확도·손실 그래프, 학습 로그
  Over/           # 과적합·오버슈팅·과소적합 실험 그래프
```

## 데이터

![](result/MNIST_데이터셋_예시.png)

## MLP vs CNN

두 모델 모두 Adam(lr = 1e-4), 200 epochs로 학습했습니다.

| | MLP | CNN |
|---|---|---|
| 테스트 정확도 | 약 0.97 | 약 0.991 |
| 학습 시간 | 평균 약 30초 | 약 17분 |
| 정확도 그래프 | ![](result/MLP/MLP_Accuracy.png) | ![](result/CNN/CNN_Accuracy.png) |
| 손실 그래프 | ![](result/MLP/MLP_Loss.png) | ![](result/CNN/CNN_Loss.png) |

CNN이 정확도는 더 높지만 학습 시간은 훨씬 오래 걸렸습니다.

![](result/result.webp)

## 학습이 잘못될 때 — 과적합 · 오버슈팅 · 과소적합

| 과적합 (Overfitting) | 오버슈팅 (학습률이 너무 큼) | 과소적합 (학습률이 너무 작음) |
|---|---|---|
| ![](result/Over/OverFitting/OverFitting_Loss1.png) | ![](result/Over/OverShooting/big_learning_rate_Loss.png) | ![](result/Over/UnderFitting/too_small_learning_rate_Loss.png) |
| 학습 손실은 계속 줄지만 검증 손실은 다시 커짐 | 손실이 줄지 않고 정확도가 약 10%(무작위 수준)에 머묾 | 손실이 거의 줄지 않음 |

## 실행 방법

```bash
pip install tensorflow matplotlib
python Scripts/MLP.py
python Scripts/Cnn_1.py
```
