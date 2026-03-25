# Troubleshooting

엣지 VLM 및 IoT 기반 HVAC 제어 시스템 실행 중 발생할 수 있는 문제와 해결 방법을 정리합니다.

---

## ❗ VLM 모델 실행 오류

### 문제

* 모델 로딩 실패
* 추론 중 메모리 부족 (Out of Memory)

### 해결 방법

* Jetson 메모리 상태 확인

```bash
free -h
```

* INT4 양자화 적용 여부 확인
* 불필요한 프로세스 종료

---

## ❗ 카메라 인식 안됨

### 문제

* 카메라 입력이 감지되지 않음

### 해결 방법

```bash
ls /dev/video*
```

* 장치가 없다면 카메라 연결 상태 확인
* 권한 문제 해결

```bash
sudo chmod 666 /dev/video0
```

---

## ❗ 성능 저하 (속도 느림)

### 문제

* FPS 낮음
* 실시간 처리 불가능

### 원인

* TensorRT 미적용
* CPU 모드 실행

### 해결 방법

* TensorRT 엔진 적용 여부 확인
* GPU 사용 설정 확인

---

## ❗ IoT 데이터 수신 실패

### 문제

* 센서 값이 들어오지 않음

### 해결 방법

* 센서 연결 상태 확인
* API 응답 테스트
* 네트워크 연결 확인 (로컬 환경 포함)

---

## ❗ HVAC 제어가 동작하지 않음

### 문제

* 제어 명령이 실행되지 않음

### 해결 방법

* controller 모듈 로그 확인
* 상태 머신 값 확인
* 잘못된 입력값(PMV 범위 등) 검증

---

## ❗ 시스템 종료 또는 오류 발생

### 해결 방법

* 로그 확인

```bash
tail -f logs/system.log
```

* 예외 발생 위치 확인 후 디버깅

---

## ❗ Jetson 환경 관련 문제

### 문제

* JetPack 또는 CUDA 관련 오류

### 해결 방법

* JetPack 버전 확인
* CUDA 및 TensorRT 재설치

---

## 🛠 디버깅 팁

* 각 모듈별 로그를 분리하여 확인
* VLM 출력(JSON) 값을 먼저 검증
* 단계별 실행으로 문제 구간 분리

---

## 🔗 관련 문서

* 👉 [[Getting Started](https://chatgpt.com/c/Getting-Started)](./Getting-Started)
* 👉 [[Development Guide](https://chatgpt.com/c/Development-Guide)](./Development-Guide)