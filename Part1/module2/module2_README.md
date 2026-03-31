# 📦 Module 2: Face Landmark Detection

## 1. 목적
얼굴의 주요 특징점(눈, 코, 입 등)을 검출하여 얼굴 구조를 파악하고, 상태 분석 및 정렬에 활용한다.

---

## 2. 입력 / 출력

### 입력
- face crop image

### 출력
- facial landmarks (x, y coordinates)

---

## 3. 사용 모델
- PFLD

---

## 4. 사용 데이터셋

### WFLW Dataset
- 약 10,000장 이미지
- 98개 landmark annotation
- 다양한 pose, expression, occlusion 포함

### 선택 이유
- 다양한 환경 포함 → 실제 상황 generalization
- dense landmark → 정밀한 상태 분석 가능

---

## 5. 선택 이유
- 경량 모델 → 실시간 처리 가능
- 다양한 환경 대응 가능

---

## 6. 평가 기준
- landmark 정확도
- pose 변화 대응
- FPS

---

## 7. 한 줄 요약
> 얼굴 구조 정보를 추출하여 상태 분석 및 정렬의 기반이 되는 핵심 모듈
