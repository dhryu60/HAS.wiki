
## 1. 개요 (Overview)
* **시나리오명:** [Light/ADL] 생활 패턴 기반 '영화 감상' 씬(Scene) 자동화
* **검증 목표:** 사용자의 특정 행동(TV 시청)과 환경 조건(어두운 조도)을 결합하여, AI가 **'사용자의 휴식 의도(Intent)'**를 파악하고 능동적으로 실내 환경을 최적화하는지 검증.
* **핵심 가치:** Proactive AI (선제적 대응), Context Awareness (맥락 인식).


<img width="816" height="536" alt="Gemini_Generated_Image_n0xgyrn0xgyrn0xg" src="https://github.com/user-attachments/assets/d65a32f8-1af5-4a25-8426-d3f0de343e0e" />

## 2. 시스템 구성 (System Configuration)

<img width="742" height="348" alt="image" src="https://github.com/user-attachments/assets/7259ae83-4aaa-4fa9-af7b-9e6bda0c0567" />


* **입력 센서 (Virtual Helper):**
    * **행동 감지:** `TV 시청 중` (Toggle) - 사용자의 활동 상태.
    * **환경 감지:** `거실 조도` (Number) - 현재 실내 밝기 (Lux).
* **제어 대상 (Action):**
    * **조명 제어:** `거실 메인 조명` Off, `데코레이션 조명` On (영화 모드 씬 적용).
* **AI 엔진:**
    * **Node-RED:** 복합 조건 논리 판단 (TV On **AND** Lux < 50).
    * **Gemini (LLM):** 상황 해석 및 사용자 친화적 자연어 보고 생성.

## 3. 검증 로직 및 절차 (Workflow)
1.  **트리거:** 사용자가 `TV 시청` 상태를 **On**으로 변경.
2.  **조건 판단 (Switch):** 현재 `거실 조도`가 **50 lux 미만(어두움)**인지 확인.
3.  **시스템 실행:** 조건 충족 시, 즉시 '영화 모드' 조명 씬을 실행(자동화).
4.  **AI 추론:** Gemini에게 **"TV를 켰고 주변이 어둡다"**는 맥락을 전달.
5.  **결과 보고:** Gemini가 상황을 **"휴식/영화 감상"**으로 해석하여 사용자에게 알림 발송.

## 4. 수행 결과 (Result)
* **테스트 환경:** 외부 조도 30 lux (가상), TV 켜짐 상태 가정.
* **AI 반응:**
    > **"TV 시청 중이시군요! 어두워서 영화 모드를 적용했어요."**
* **결과 분석:**
    * 단순히 "조명이 켜졌습니다"가 아니라, **"TV 시청 중"이라는 맥락(Context)을 정확히 언급**함.
    * "어두워서"라는 **조치에 대한 근거(Reasoning)**를 명확히 제시함.
    * 사용자가 별도의 명령(음성/앱 제어)을 하지 않아도 알아서 환경을 조성함.

<img width="500" height="414" alt="image" src="https://github.com/user-attachments/assets/fd2f780c-235d-42df-990b-a4fd59651710" />


## 5. 성과 및 시사점 (Key Key Takeaways)
* **맥락 인식(Context Awareness) 성공:** 단일 센서(동작 감지)에 의존하던 기존 방식에서 벗어나, **기기 상태(TV)와 환경 센서(조도)를 융합(Sensor Fusion)**하여 오작동 없는 정교한 자동화를 구현함.
* **감성적 UX 제공:** 딱딱한 기계적 로그 
대신, 마치 집사가 옆에서 챙겨주는 듯한 **대화형 인터페이스**를 구축하여 사용자 만족도를 높임.

플로우 : [flows_상황 인식형 조명 자동화.json](https://github.com/user-attachments/files/23786578/flows_.json)

---
