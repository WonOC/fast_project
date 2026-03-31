# 📦 Module 5: State Estimation (DMS)

## 1. 목적
얼굴 랜드마크를 기반으로 운전자의 상태(졸음, 전방 미주시)를 판단한다.

---

## 2. 입력 / 출력

### 입력
- facial landmarks (프레임별)
- 시간 정보 (프레임 누적)

### 출력
- eye status (open/closed)
- head status (normal/abnormal)
- drowsiness flag
- warning signal

---

## 3. 사용 데이터 / 방식

### 데이터
- 별도 학습 데이터셋 없이 landmark 기반 규칙 사용
- WFLW landmark index 체계 참고

### 방식
- Rule-based (EAR / HR / SR)

---

## 4. 핵심 지표

### EAR (Eye Aspect Ratio)
- 눈 감김 판단

### HR (Head Rate)
- 고개 방향

### SR (Stare Rate)
- 전방 주시 여부

---

## 5. Decision Logic

```
if EAR < threshold:
    eye_fail += 1

if head abnormal:
    head_fail += 1

if eye_fail or head_fail 지속시간 > 3초:
    warning 발생
```

---

## 6. 선택 이유
- 데이터 의존도 낮음
- 해석 가능성 높음
- 실시간 처리 가능

---

## 7. 평가 기준
- 졸음 감지 정확도
- false alarm rate
- 반응 시간

---

## 8. 한 줄 요약
> 얼굴 landmark 기반으로 운전자 상태를 실시간으로 추정하는 DMS 핵심 모듈
