# 📌 Real-Time Identity-aware DMS System
## Face Recognition + Landmark 기반 운전자 모니터링 시스템

---

# 1. 프로젝트 개요

## 1.1 목적
기존 Driver Monitoring System(DMS)은 운전자 상태(졸음, 전방 미주시)만을 판단하고, 운전자 식별을 고려하지 않는 한계가 있다.  
본 프로젝트에서는 Face Recognition을 결합하여 **운전자 식별 기반 DMS 시스템**을 설계하고, 실시간 웹캠 환경에서 동작하는 시스템을 구현한다.

---

## 1.2 핵심 아이디어

- Face Detection → Landmark → Recognition → State Estimation
- **운전자 식별 + 상태 분석 결합**
- 등록된 사용자만 모니터링 수행
- 미등록 사용자 → unknown 처리

---

## 1.3 전체 시스템 구조

```
Webcam
 → Face Detection
 → Face Recognition
 → Face Landmark
 → State Estimation (EAR / HR / SR)
 → Decision Engine
 → Visualization
```

---

# 2. 시스템 요구사항

## 2.1 기능 요구사항

- 실시간 얼굴 검출
- 얼굴 랜드마크 추출
- 얼굴 인식 (등록자 식별)
- 졸음 및 전방 미주시 판단
- unknown 사용자 처리
- 시각화 (bbox, 상태, FPS)

---

## 2.2 성능 요구사항

- 실시간 처리 (≥ 15 FPS)
- 다양한 환경 대응 (조명, 각도)
- 안정적인 detection 및 tracking
- false alarm 최소화

---

# 3. 모듈 설계

## Module 1. Face Detection
- 입력: 이미지 / webcam frame
- 출력: bounding box, confidence
- 모델: RetinaFace

## Module 2. Face Landmark Detection
- 입력: face crop
- 출력: landmarks
- 모델: PFLD

## Module 3. Face Alignment
- 입력: landmarks
- 출력: aligned face
- 방법: affine transform

## Module 4. Face Recognition
- 입력: aligned face
- 출력: embedding, identity
- 모델: ArcFace

## Module 5. Enrollment & Matching
- DB 구축, similarity 계산, threshold 기반 unknown 처리

## Module 6. State Estimation
- EAR, HR, SR 기반 졸음/주의 상태 판단

## Module 7. Decision Engine
- 등록 사용자 → DMS 수행
- 미등록 사용자 → 경고

## Module 8. Webcam Pipeline
- 전체 시스템 통합 및 시각화

---

# 4. 실험 계획

- Detection 정확도 및 안정성 평가
- Landmark 안정성 실험
- Recognition threshold tuning
- Alignment 효과 비교
- DMS 정확도 및 false alarm 분석
- 전체 시스템 FPS 및 latency 측정

---

# 5. 평가 지표

- FPS
- Recognition accuracy
- False Positive / Negative
- Drowsiness detection accuracy
- Unknown detection accuracy

---

# 6. 기대 효과

- 운전자 식별 기반 DMS 구현
- 개인 맞춤형 모니터링 가능
- ADAS 확장 가능

---

# 7. 향후 개선 방향

- 딥러닝 기반 DMS
- personalization 강화
- 저조도 환경 대응
- edge 최적화

---

# 8. 한 줄 요약

Face Recognition을 결합한 실시간 운전자 식별 기반 Driver Monitoring System 구현
