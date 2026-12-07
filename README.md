## 안녕하세요, 임베디드 리눅스 BSP·펌웨어 개발자를 준비하는 홍성록입니다.

부트로더·커널·디바이스 드라이버부터 STM32 펌웨어까지, **보드 위에서 직접 돌아가는 코드**를 만듭니다.
여러 보드를 TCP·Wi-Fi·Bluetooth로 묶고, 제한된 하드웨어에서 성능을 재고 개선하는 일을 좋아합니다.

- 🎓 KDT AI캠퍼스 온디바이스AI SW개발 1기 (2026.07 ~ 2027.02)
- 🔧 관심 분야: 임베디드 리눅스 BSP(U-Boot·커널·디바이스 드라이버), MCU 펌웨어(STM32·FreeRTOS), 엣지 AI 추론 최적화

### 🛠 Tech Stack

| 분야 | 기술 |
|---|---|
| Embedded | C · STM32 HAL · FreeRTOS · UART / I2C / ADC / PWM / RTC |
| Embedded Linux | Raspberry Pi · Jetson Nano · U-Boot · 커널 디바이스 드라이버 · Device Tree · Yocto · TCP 소켓 · Bluetooth (RFCOMM) · systemd |
| Edge AI | Python · YOLOv8 · ONNX · TensorRT · OpenCV |
| Etc | Git · Qt 6 · PySide6 · MySQL/SQLite · Arduino |

### 🚀 Projects

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| 🤖 [**모비 (Mobi)**](https://github.com/carebot-team/care-robot) | 혼자 계신 어르신 곁에서 감정을 표현하고, 이상 징후가 있으면 직접 찾아가 확인하는 돌봄 로봇. **플랫폼·BSP, ROS 2 담당** (4인 팀, 팀장 / 진행 중) | Jetson Orin Nano, ROS 2 Jazzy, TurtleBot3, ESP32-S3, STM32 |
| 🐧 [**Practice-RPi-BSP**](https://github.com/rapagoo/Practice-RPi-BSP) | Raspberry Pi 4 BSP 실습. U-Boot·커널 수정(시스템 콜 추가), LED·key 디바이스 드라이버 단계별 구현, Yocto 레이어 작성 | C, U-Boot, Linux Kernel, Device Tree, Yocto |
| 🚲 [**Project-NOSTOS**](https://github.com/rapagoo/Project-NOSTOS) | 그룹 라이딩 중 속도·환경·안전 신호를 공유하는 3노드 임베디드 시스템. **STM32 펌웨어 담당** (팀) | C, STM32F411, FreeRTOS, ESP32-S3 BLE Mesh |
| 🎎 [**Project-Mugunghwa**](https://github.com/rapagoo/Project-Mugunghwa) | Jetson·Pi·STM32·Arduino 4보드로 만든 "무궁화 꽃이 피었습니다" 게임. **Pi 경기 제어·통신 연동, Jetson 추론 담당**, TensorRT로 **12.76 → 18.53 FPS** (팀 2명) | C, Raspberry Pi, Jetson, YOLOv8-pose, TensorRT |
| 🏋️ [**Project-WorkoutPoseChecker**](https://github.com/rapagoo/Project-WorkoutPoseChecker) | 웹캠으로 스쿼트·팔굽혀펴기 자세와 횟수를 판정하는 데스크톱 앱 (팀) | Python, YOLO Pose, OpenCV, PySide6 |
| (생성형 AI 프로젝트) | 진행 중, 완료 후 공개 | |

### 📚 Practice

**펌웨어·IoT**
- [Practice-Firmware](https://github.com/rapagoo/Practice-Firmware) — STM32 UART·ADC·I2C 센서·RTC·Timer/PWM, FreeRTOS 동기화
- [Practice-IoT](https://github.com/rapagoo/Practice-IoT) — Arduino·STM32 + HC-06·ESP8266으로 IoT 서버 연동, 센서 값을 MySQL에 저장
- [Practice-C-Cpp](https://github.com/rapagoo/Practice-C-Cpp) — 비트 연산·엔디언, app/cli/hw 계층으로 나눈 UART CLI, C++ 기초, 『Effective C』 2판 장별 연습문제 풀이 (진행 중)

**임베디드 리눅스**
- [Practice-BSP](https://github.com/rapagoo/Practice-BSP) — Orange Pi Zero 3(H618)로 Bootlin 과정 개인 진행 중: TF-A·U-Boot → 커널 → rootfs → I2C 드라이버
- [Practice-Linux](https://github.com/rapagoo/Practice-Linux) — TCP 소켓·select() 채팅, gcc·make·정적/동적 라이브러리, gdb, 프로세스·IPC
- [Practice-Qt](https://github.com/rapagoo/Practice-Qt) — Qt 6로 드라이버·소켓·차트·SQLite·웹캠을 묶은 Raspberry Pi IoT 클라이언트

**AI**
- [Practice-AI](https://github.com/rapagoo/Practice-AI) — pandas·scikit-learn → CNN → YOLO 커스텀 학습, TOPST AI-G 온디바이스 AI (예정)
