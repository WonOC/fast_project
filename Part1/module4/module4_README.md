# 📦 Module 4: Face Recognition

## 1. 목적
입력 얼굴이 누구인지 식별한다.

---

## 2. 입력 / 출력

### 입력
- aligned face image

### 출력
- embedding vector
- identity
- similarity score

---

## 3. 사용 모델
- ArcFace

---

## 4. 사용 데이터셋

### K-Face Dataset
- 약 1000명
- 다양한 조명, 각도, 표정 포함

### + Custom Enrollment Dataset
- 웹캠 기반 직접 수집
- 사용자별 얼굴 이미지

---

## 5. 선택 이유
- ArcFace → 높은 분리 성능
- embedding 기반 비교 가능

---

## 6. 평가 기준
- recognition accuracy
- threshold tuning
- unknown detection

---

## 7. 한 줄 요약
> 얼굴을 embedding으로 변환하여 사용자 식별을 수행하는 핵심 모듈
