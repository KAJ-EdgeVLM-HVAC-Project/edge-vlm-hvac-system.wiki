
# Development Guide

엣지 VLM 및 IoT 기반 HVAC 제어 시스템의 개발 구조와 규칙을 설명합니다.

---

## 🏗 시스템 아키텍처

본 시스템은 **VLM + IoT 하이브리드 구조**로 구성됩니다.

### 주요 구성 요소

* **VLM (Qwen2.5-VL)**
  → 카메라 이미지를 분석하여 재실자 상태(인원 수, 활동량, 착의량 등)를 추론

* **IoT Sensor Module**
  → 온도, 습도 등 환경 데이터를 수집

* **State Machine**
  → 공간 상태를 4단계로 분류하여 제어 전략 결정
  (EMPTY → ARRIVAL → STEADY → PRE_DEPARTURE)

* **PMV Engine (ISO 7730)**
  → 열 쾌적성 계산

* **HVAC Controller**
  → 목표 온도 및 풍량 제어

* **Energy Monitor**
  → 소비 전력 및 절감률 추적

---

## 📁 프로젝트 구조

```
project/
 ├── main.py
 ├── vlm/                # VLM 추론 관련 코드
 ├── iot/                # 센서 데이터 처리
 ├── controller/         # HVAC 제어 로직
 ├── state_machine.py    # 상태 전이 로직
 ├── energy_monitor.py   # 에너지 모니터링
 ├── utils/              # 공통 유틸
 └── logs/               # 로그 파일
```

---

## ⚙️ 핵심 개발 흐름

### 1. VLM 추론

* 입력: 카메라 이미지
* 출력: JSON 데이터

```json
{
  "people_count": 3,
  "activity": "high",
  "clothing": "light",
  "heat_source": true
}
```

---

### 2. 데이터 융합

* VLM 결과 + IoT 센서 데이터 결합
* 하나의 상태 판단 입력으로 사용

---

### 3. State Machine

* EMPTY → ARRIVAL → STEADY → PRE_DEPARTURE
* 시간 흐름 기반 상태 전이

---

### 4. PMV 기반 제어

* ISO 7730 기준 쾌적성 계산
* 목표 온도 및 풍량 결정

---

### 5. 제어 실행

* HVAC 장치에 제어 명령 전달
* Energy Monitor로 결과 기록

---

## 🚀 개발 규칙

### 브랜치 전략

* `feature/기능명`
* `fix/버그명`
* `refactor/리팩토링`

---

### 커밋 메시지 규칙 (Conventional Commits)

* `feat:` 기능 추가
* `fix:` 버그 수정
* `docs:` 문서 수정
* `refactor:` 구조 개선

---

### 코드 스타일

* Python PEP8 준수
* 함수 단위로 책임 분리
* 하드코딩 값 최소화

---

## 🧪 테스트

```bash
pytest
```

---

## ⚠️ 개발 시 주의사항

* VLM 추론 결과는 반드시 JSON 형식으로 정규화
* 원본 이미지는 메모리에서 즉시 삭제 (Privacy)
* Jetson 환경에서 메모리 사용량 관리 필수
* TensorRT 적용 여부 확인

---

## 🔗 관련 문서

* 👉 [[Getting Started](https://chatgpt.com/c/Getting-Started)](./Getting-Started)
* 👉 [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](./Troubleshooting)