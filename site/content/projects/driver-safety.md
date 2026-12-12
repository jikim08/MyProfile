---
title: "운전자 비전·생체신호 기반 긴급 대응 안전 시스템"
type: page
---

DH오토웨어와 연계하여 카메라 영상과 ECG·PPG 생체신호로 운전자 상태를 판단하고,
경고·감속·갓길 정차·e-Call 전송까지 연결하는 안전 시스템을 개발했습니다.
**2026-2 산학실전캡스톤에서 대상을 수상했으며, 본선 발표를 맡았습니다.**

- **프로젝트 기간:** 2026년 2학기
- **진행 형태:** DH오토웨어 연계 팀 프로젝트 · 핸들꽉잡아 · 4인
- **사용 기술:** Python · Unity · C# · Raspberry Pi · Arduino Nano · ECG·PPG 센서 · MQTT
- **담당 역할:** 생체신호 수집·분석, Unity 기반 긴급 대응 시뮬레이션 및 연동, 본선 발표
- **진행 상태:** 완료
- **수상:** 2026-2 산학실전캡스톤 대상
- **소스 코드:** [GitHub](https://github.com/xofls01/multimodal-driver-monitoring-ecall)

## 프로젝트 소개

졸음운전이나 전방주시 이탈, 운전 중 응급상황처럼
운전자가 차량을 제어하거나 직접 구조를 요청하기 어려운 상황에 대응하기 위한 프로젝트입니다.

카메라 영상과 생체신호를 함께 분석해 운전자 상태를 정상·주의·위험으로 구분하고,
판단 결과를 Unity 주행 시뮬레이션과 연결했습니다.
위험 상태에서는 비상등 점등과 감속, 갓길 정차에 이어
운전자 위치와 상태를 관제 화면으로 전달하는 흐름을 구현했습니다.

{{< figure src="/images/projects/driver-safety/system-overview.webp" link="/images/projects/driver-safety/system-overview.webp" alt="영상·생체신호 입력에서 상태 판단, Unity 차량 대응, e-Call로 이어지는 시스템 구성도" caption="영상·생체신호 분석부터 차량 대응과 긴급 연락까지 연결한 전체 시스템 구성" class="project-figure" width="1600" height="743" loading="lazy" >}}

## 시스템 구성

### 영상·생체신호 수집과 상태 판단

ECG·PPG 센서와 카메라를 연결하고,
Arduino Nano와 Raspberry Pi를 활용해 신호를 수집했습니다.
수집한 영상과 생체신호는 PC에서 실시간으로 확인할 수 있도록 구성했습니다.

{{< figure src="/images/projects/driver-safety/sensor-hardware.webp" link="/images/projects/driver-safety/sensor-hardware.webp" alt="ECG·PPG 센서와 Raspberry Pi를 연결한 핸들 및 모니터링 장비" caption="센서와 Raspberry Pi를 연결한 핸들 기반 실험 환경" class="project-figure" width="1600" height="1200" loading="lazy" >}}

영상에서는 YOLO26n·YOLO26n-pose와 MediaPipe Face Mesh·Hands로
눈 감김, 머리 방향, 상체 움직임, 손동작과 물체 정보를 추출했습니다.
행동의 지속 시간과 반복 횟수를 기준으로 졸음과 전방주시 이탈 등의 징후를 판단했습니다.

생체신호에서는 직접 설계한 1D-CNN으로 ECG를 분석하고,
사전학습된 PaPaGei-S 인코더와 별도 분류기로 PPG를 분석했습니다.
모델은 정상·주의·위험·측정 불가를 분류하며,
센서 접촉과 신호 품질, ECG·PPG 간 심박수 일치 여부를 함께 확인했습니다.
최종 운전자 상태는 비전과 생체신호 판단을 종합해 결정했습니다.

### Unity 기반 차량 대응

운전자 상태 판단 결과를 실시간으로 전달받아,
상태별 차량 대응을 가상 주행 환경에서 재현했습니다.

| 상태 | 차량 대응 |
| --- | --- |
| 정상 | 정속 주행과 차선에 맞춘 직진 주행 유지 |
| 주의 | 경고 UI와 경고음 출력, 창문 자동 개방 |
| 위험 | 위험 경고, 비상등 작동, 감속·갓길 정차, e-Call 전송 알림 |

주의 상태에서는 CAN 기반 주행 정보를 활용한 보정도 구성했습니다.
차속·조향각·가속페달 입력 등을 바탕으로 급가속과 급조향을 감지하고,
가속 제한과 조향 보정이 작동하도록 구현했습니다.

{{< figure src="/images/projects/driver-safety/integrated-demo.webp" link="/images/projects/driver-safety/integrated-demo.webp" alt="운전자 영상·생체신호 모니터링 화면과 Unity 주행 시뮬레이션을 함께 실행한 모습" caption="운전자 상태 판단 결과와 Unity 차량 대응을 연결한 통합 시연 화면" class="project-figure" width="1600" height="855" loading="lazy" >}}

### MQTT 기반 e-Call

위험 상황이 발생하면 Raspberry Pi에서 긴급 메시지를 생성하고,
Eclipse Mosquitto MQTT 브로커를 통해 관제 화면으로 전달했습니다.

메시지에는 발생 시각, 운전자 상태와 판단 사유, 심박수,
차량 위치와 진행 방향, 차량 정보 등을 담았습니다.
운전자 이미지는 사전 동의 여부에 따라 사용하도록 구성했습니다.

{{< figure src="/images/projects/driver-safety/ecall-dashboard.webp" link="/images/projects/driver-safety/ecall-dashboard.webp" alt="테스트 긴급 알림의 상태·사유·심박·가상 위치·차량 정보를 표시한 e-Call 수신 화면" caption="테스트 시나리오의 상태·위치·차량 정보를 전달받은 e-Call 관제 화면" class="project-figure project-figure--compact" width="1077" height="1200" loading="lazy" >}}

## 담당한 부분

ECG·PPG 센서 연결과 데이터 수집·분석을 담당했습니다.
센서에서 읽은 신호의 파형과 품질을 확인하고,
운전자 상태 판단에 활용할 수 있도록 생체신호 처리 과정을 다뤘습니다.

Unity에서는 운전자 상태에 따른 경고와 긴급 대응 시나리오를 구성하고,
Python의 상태 판단 결과가 차량 동작으로 이어지도록 연동했습니다.
상태 변화에 따라 경고, 감속, 갓길 정차가 실행되는 과정을 시뮬레이션으로 구현했습니다.

산학실전캡스톤 본선에서는 발표를 맡아
프로젝트의 문제 정의와 시스템 구성, 구현 결과를 소개했습니다.

## 검증 및 결과

정상 운전, 졸음운전 모사, 전방주시 이탈, 응급상황 모사 시나리오를 구성해
상태 판단부터 차량 대응과 e-Call 전송까지 연결되는 흐름을 시연했습니다.

{{< figure src="/images/projects/driver-safety/company-demo.webp" link="/images/projects/driver-safety/company-demo.webp" alt="DH오토웨어 기업 미팅에서 프로젝트 결과를 발표하고 시스템을 시연하는 모습" caption="기업 미팅에서 진행한 프로젝트 결과 발표와 시스템 시연" class="project-figure" width="1440" height="1200" loading="lazy" >}}

발표자료에 정리한 모델 평가 결과는 다음과 같습니다.

| 평가 항목 | 결과 |
| --- | --- |
| 비전 이상 감지율(TPR) | 91.67% |
| 비전 오탐율(FPR) | 12.5% |
| ECG 분류 정확도 | 89.0% |
| PPG 분류 정확도 | 92.4% |

프로젝트를 완료하고 **2026-2 산학실전캡스톤 대상을 수상했습니다.**
