# 🚀 Main Pipeline: Real-Time Webcam System

## 1. 목적
모든 모듈을 통합하여 실시간 웹캠 기반 운전자 모니터링 시스템을 구현한다.

---

## 2. 전체 흐름

```
Webcam
 → Face Detection
 → Face Recognition
 → Face Landmark
 → State Estimation
 → Decision Engine
 → Visualization
```

---

## 3. 입력 / 출력

### 입력
- webcam stream

### 출력
- bbox + identity
- 상태 정보 (EAR, HR)
- 경고 메시지
- FPS

---

## 4. 주요 기능
- 실시간 얼굴 검출
- 사용자 식별
- 졸음 및 전방 미주시 감지
- unknown 사용자 처리
- 시각화

---

## 5. 성능 목표
- ≥ 15 FPS
- 안정적인 detection & recognition
- 낮은 latency

---

## 6. 평가 기준
- 전체 FPS
- end-to-end latency
- 시스템 안정성
- 사용자 경험

---

## 7. 한 줄 요약
> 모든 모듈을 통합하여 실시간으로 동작하는 운전자 식별 기반 DMS 시스템
