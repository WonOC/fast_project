# 📦 Module 6: Identity-aware Decision Engine

## 1. 목적
운전자 식별 결과와 상태 분석 결과를 결합하여 최종 판단을 수행한다.

---

## 2. 입력 / 출력

### 입력
- identity (recognized / unknown)
- state estimation 결과

### 출력
- monitoring 수행 여부
- 경고 메시지
- 시스템 상태

---

## 3. 핵심 로직

```
if identity == registered:
    run DMS
else:
    show "Unknown Driver"
    제한 또는 경고
```

---

## 4. 확장 기능
- 사용자별 threshold 설정
- personalization
- access control

---

## 5. 선택 이유
- 기존 DMS의 한계 해결 (운전자 미식별)
- 현실 환경 반영 (다중 사용자)

---

## 6. 평가 기준
- unknown detection accuracy
- 사용자 분기 정확도
- 시스템 안정성

---

## 7. 한 줄 요약
> 운전자 식별 결과를 기반으로 DMS를 제어하는 시스템 통합 의사결정 모듈
