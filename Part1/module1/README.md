# 📦 Module 1: Face Detection

## 1. 목적
본 모듈은 입력 이미지 또는 웹캠 프레임에서 얼굴의 위치를 검출하는 것을 목표로 한다.  
Face Detection은 전체 시스템의 첫 단계로, 이후 Landmark, Recognition, DMS 성능에 직접적인 영향을 준다.

---

## 2. 입력 / 출력

### 입력
- Image (BGR / RGB)
- Webcam frame

### 출력
- Bounding Box (x1, y1, x2, y2)
- Confidence score

---

## 3. 사용 모델

### RetinaFace

---

## 4. 사용 데이터셋

### WIDER FACE Dataset

- 약 32,000장의 이미지
- 약 390,000개 이상의 얼굴 bounding box 포함
- 다양한 환경 (조명, 가림, 각도, crowd scene)

### 선택 이유

- 다양한 환경 데이터 포함 → 실제 환경 일반화 성능 확보
- 작은 얼굴, 가려진 얼굴 등 challenging case 포함
- Face Detection benchmark dataset으로 널리 사용

---

## 5. 모델 선택 이유

- Single-stage 구조 → 빠른 처리 속도
- 얼굴 bounding box + landmark 동시 예측 (multi-task learning)
- 다양한 pose 및 환경 대응 가능
- 이후 alignment 및 recognition 안정성 향상

---

## 6. 처리 흐름

```
Input Image
 → Preprocessing
 → RetinaFace Inference
 → Bounding Box 추출
 → Confidence Filtering
 → Output
```

---

## 7. 구현 상세

### 7.1 Preprocessing
- 이미지 resize (필요 시)
- normalization

### 7.2 Inference
- RetinaFace 모델 forward

### 7.3 Post-processing
- confidence threshold 적용
- NMS (Non-Maximum Suppression)

---

## 8. 실험 계획

### 8.1 환경 변화 테스트
- 조명 변화
- 얼굴 각도 변화
- 거리 변화

### 8.2 성능 평가
- Detection accuracy
- False Positive rate
- False Negative rate

### 8.3 속도 평가
- FPS 측정
- latency 측정

---

## 9. 평가 지표

- Precision / Recall
- Detection rate
- FPS

---

## 10. 고려 사항 (Trade-off)

- Accuracy vs Speed
- Threshold tuning
- Multi-face 처리 여부

---

## 11. 확장 가능성

- YOLO 기반 face detection 비교
- 경량 모델 (mobile optimization)
- tracking 추가 (SORT, DeepSORT)

---

## 12. 파일 구조

```
module1/
├── detector.py
├── test_detector.py
└── README.md
```

---

## 13. 한 줄 요약

> Face Detection은 전체 파이프라인의 입력 품질을 결정하는 핵심 모듈로, 정확하고 다양한 환경에 robust한 검출이 중요하다.
