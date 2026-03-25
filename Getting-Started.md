# Getting Started

엣지 VLM 및 IoT 기반 HVAC 제어 시스템을 처음 실행하는 방법을 안내합니다.

---

## 📌 프로젝트 개요

본 프로젝트는 NVIDIA Jetson 기반에서 동작하는 **완전 오프라인 HVAC 제어 시스템**입니다.
카메라 + IoT 데이터를 활용하여 재실자의 열 쾌적성(PMV)을 예측하고 공조를 자동 제어합니다.

---

## ⚙️ 요구 사항

### Hardware

* NVIDIA Jetson Orin Nano (8GB 권장)
* USB Camera

### Software

* Python 3.10+
* JetPack 6.0
* Docker (선택)

---

## 📦 설치 방법

```bash
git clone https://github.com/your-repo.git
cd your-repo
pip install -r requirements.txt
```

---

## 🚀 실행 방법

```bash
python main.py
```

---

## 🔄 시스템 동작 흐름

1. 카메라 이미지 캡처
2. VLM 모델 추론 (Met, Clo, 인원 수 등)
3. IoT 센서 데이터 수집
4. PMV 계산
5. HVAC 제어 실행

---

## ⚠️ 주의사항

* Jetson 환경에서 실행하는 것을 권장합니다.
* CPU 환경에서는 추론 속도가 매우 느릴 수 있습니다.
* TensorRT 최적화가 적용되지 않은 경우 성능이 저하될 수 있습니다.

---

## 📚 문서

* 👉 [[Development Guide](https://chatgpt.com/c/Development-Guide)](./Development-Guide)
* 👉 [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](./Troubleshooting)