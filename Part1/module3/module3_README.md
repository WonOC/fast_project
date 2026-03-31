# 📦 Module 3: Face Alignment

## 1. 목적
얼굴을 정렬하여 recognition 성능을 안정화한다.

---

## 2. 입력 / 출력

### 입력
- landmarks

### 출력
- aligned face image

---

## 3. 사용 데이터셋
- 별도 학습 없음
- Landmark 결과 기반 처리

---

## 4. 방법
- eye 기준 affine transform
- 고정 크기 normalization

---

## 5. 선택 이유
- pose variation 제거
- recognition embedding 안정화

---

## 6. 평가 기준
- alignment 전/후 성능 비교
- embedding variance

---

## 7. 한 줄 요약
> 얼굴 정렬을 통해 recognition 성능을 향상시키는 전처리 모듈
