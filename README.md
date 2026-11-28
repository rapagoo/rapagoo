## 안녕하세요, 임베디드·펌웨어 개발자를 준비하는 홍성록입니다 👋

STM32 펌웨어부터 Raspberry Pi·Jetson 위의 리눅스 애플리케이션까지, **보드 위에서 직접 돌아가는 코드**를 만듭니다.
여러 보드를 TCP·Wi-Fi·Bluetooth로 묶고, 제한된 하드웨어에서 성능을 재고 개선하는 일을 좋아합니다.

- 🎓 KDT AI캠퍼스 온디바이스AI SW개발 1기 (2026.07 ~ 2027.02)
- 🔧 관심 분야: MCU 펌웨어(STM32·FreeRTOS), 임베디드 리눅스 통신, 엣지 AI 추론 최적화

### 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| Embedded | C · STM32 HAL · FreeRTOS · UART / I2C / ADC / PWM / RTC |
| Embedded Linux | Raspberry Pi · Jetson Nano · TCP 소켓 · Bluetooth (RFCOMM) · systemd |
| Edge AI | Python · YOLOv8 · ONNX · TensorRT · OpenCV |
| Etc | Git · PySide6 · TypeScript / Next.js |

### 🚀 Projects

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| 🎎 [**Project-Mugunghwa**](https://github.com/rapagoo/Project-Mugunghwa) | Jetson·Pi·STM32·Arduino 4보드로 만든 "무궁화 꽃이 피었습니다" 게임. **Pi 경기 제어·통신 연동, Jetson 추론 담당**, TensorRT로 **12.76 → 18.53 FPS** (팀 2명) | C, Raspberry Pi, Jetson, YOLOv8-pose, TensorRT |
| 🚲 [**Project-NOSTOS**](https://github.com/rapagoo/Project-NOSTOS) | 그룹 라이딩 중 속도·환경·안전 신호를 공유하는 3노드 임베디드 시스템. **STM32 펌웨어 담당** (팀) | C, STM32F411, FreeRTOS, ESP32-S3 BLE Mesh |
| 🏋️ [**Project-WorkoutPoseChecker**](https://github.com/rapagoo/Project-WorkoutPoseChecker) | 웹캠으로 스쿼트·팔굽혀펴기 자세와 횟수를 판정하는 데스크톱 앱 (팀) | Python, YOLO Pose, OpenCV, PySide6 |
| (생성형 AI 프로젝트) | 진행 중, 완료 후 공개 | |

### 📚 Practice

- [Practice-Firmware](https://github.com/rapagoo/Practice-Firmware) — STM32 UART·ADC·I2C 센서·RTC·Timer/PWM, FreeRTOS 동기화
- [Practice-Linux](https://github.com/rapagoo/Practice-Linux) — TCP 소켓 파일 전송, `select()` 1:1 채팅
- [코딩 테스트](https://github.com/rapagoo/algo) — 백준 C++ 풀이 · [프로그래머스](https://github.com/rapagoo/coding-test)

### 🌱 Side Project

- [SoloShift](https://github.com/rapagoo/SoloShift) — 혼자 공부·구직하는 하루를 출근·목표·집중 세션·퇴근 흐름으로 관리하는 웹앱 · Next.js, TypeScript
