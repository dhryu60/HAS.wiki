

### 1. 개요 및 목표

이 문서는 개방형 스마트 홈 플랫폼인 Home Assistant (HA)에 Google Gemini 모델 기반의 **Google Generative AI Conversation** 통합을 설치하고 설정하는 과정을 상세히 기술합니다. 최종 목표는 HA의 **Assist (도우미)** 기능을 통해 **한국어 자연어 명령**으로 스마트 기기를 제어하는 것입니다.

### 2. 사전 준비 및 통합 설치

#### 2.1 Gemini API 키 발급
Gemini 모델에 접근하기 위한 API 키를 [[Google AI Studio](https://ai.google.dev/aistudio)](https://ai.google.dev/aistudio)에서 발급받아 안전하게 보관합니다.

#### 2.2 통합 설치
Home Assistant **설정** > **기기 및 서비스** > **+ 통합 추가**에서 `Google Generative AI Conversation`을 검색하여 설치하고, 발급받은 API 키를 입력합니다.

<img width="794" height="616" alt="image" src="https://github.com/user-attachments/assets/37baba98-3997-4efc-a2ce-7c91a7fe8514" />


#### **[그림 1] Google Generative AI 통합 서비스 목록**
(사용자가 올린 이미지: `image_79af07.png`)

### 3. 핵심 구성 및 제어 권한 부여 (Tools 활성화)

통합 설치 후, Gemini가 Home Assistant의 기능을 사용할 수 있도록 **도구(Tools)**를 활성화해야 합니다.

1.  **설정** > **기기 및 서비스** > **Google Gemini 통합** 페이지로 이동합니다.
2.  **Google AI Conversation (Conversation agent)** 항목의 오른쪽 **톱니바퀴 아이콘 (⚙️)**을 클릭하여 상세 설정 화면으로 진입합니다.

<img width="341" height="369" alt="image" src="https://github.com/user-attachments/assets/24869936-745e-461e-8d32-c5f5bbb72e70" />

#### **[그림 2] Google AI Conversation 상세 설정: Home Assistant 제어 권한(Assist) 부여**
(사용자가 올린 이미지: `image_7a1f88.png`)

* **`Control Home Assistant`** 섹션의 **`Assist`**가 반드시 **체크(✅)**되어 있어야 합니다. 이 옵션이 Gemini에게 HA 엔티티를 제어할 수 있는 권한을 부여합니다.

### 4. Assist 파이프라인 설정 및 문제 해결 (NLU 활성화)

초기 테스트에서 한국어 명령이 실패한 주요 원인은 **대화 에이전트**와 **언어 설정 불일치**였습니다.

#### 4.1 초기 오류 (언어/에이전트 미지정)

초기 설정에서 Gemini가 한국어를 이해하지 못하고 **Home Assistant의 제어 도구**를 호출하지 못했습니다.


<img width="297" height="379" alt="image" src="https://github.com/user-attachments/assets/a4490931-8b3e-4b3b-8d7f-82f241b6bd22" />

#### **[그림 3] 연동 초기 테스트: 대화 에이전트 미지정 또는 언어 설정 문제로 인한 명령 실패**
(사용자가 올린 이미지: `image_7a095e.png` 또는 `image_7a149f.png`의 실패 화면 중 하나)

#### 4.2 대화 에이전트 지정 (해결의 핵심)

텍스트 명령이 Gemini로 전달되도록 **Assist 파이프라인의 대화 에이전트**를 변경해야 합니다.

1.  **설정** > **음성 어시스턴트**로 이동합니다.
2.  기존에 사용하던 **`Home Assistant ★`** 파이프라인 오른쪽 **점 세 개 메뉴 (⋮)**를 클릭하여 **`편집`**으로 진입합니다.



#### **[그림 4] Assist 파이프라인 편집: '대화 에이전트' 설정 화면**
(사용자가 올린 이미지: `image_7a88e4.png`)

* **`대화 에이전트`** 드롭다운 메뉴를 클릭하여 **`Home Assistant`**에서 **`Google AI Conversation`**으로 변경합니다.
* `언어` 설정이 **`한국어`**로 되어 있는지 확인 후 저장합니다.

#### 4.3 엔티티 노출 확인

Gemini가 특정 기기를 제어하려면, 해당 기기(엔티티)가 Home Assistant의 Assist 기능에 노출되어 있어야 합니다.

1.  **설정** > **음성 어시스턴트** > **`Home Assistant ★`** 파이프라인 **편집** 화면으로 이동합니다.
2.  화면 하단의 **'노출된 구성 요소'** 목록에서 제어하고자 하는 엔티티(예: `climate.거실_온도조절기` 또는 `light.침실_조명`)가 포함되어 있는지 확인합니다.


<img width="445" height="512" alt="image" src="https://github.com/user-attachments/assets/3bf95177-a029-4eae-a04d-672b7baa2f56" />

#### **[그림 5] Home Assistant Assist 파이프라인 관리 화면 (엔티티 노출 확인)**
(사용자가 올린 이미지: `image_7a7a39.png`)

### 5. 최종 테스트 및 결과

위의 모든 설정을 완료하고 **대화 에이전트**를 **Google AI Conversation**으로 변경한 후, Assist 창에서 한국어 명령을 시도하면 성공적으로 기기를 제어하고 맥락을 이해하는 것을 확인할 수 있습니다.


<img width="354" height="353" alt="image" src="https://github.com/user-attachments/assets/5e67ab58-6190-4ce3-b492-20fa235516d8" />

#### **[그림 6] 최종 연동 성공: 한국어 자연어 명령 및 맥락 인식을 통한 기기 제어 성공**
(사용자가 올린 이미지: `image_7af21b.png`)

* **특징:** 복합적인 질의 및 답변(`집에 어떤 창문이 있니?`), 목록 제공(`거실 창문, 복도 창문...`), 전체 제어 명령(`전부 닫아 줘`) 등 고급 자연어 처리 기능이 정상 작동합니다.

### 6. 결론: HA 통합과 외부 자동화 도구(n8n)의 역할 분담

Google Generative AI Conversation 통합은 **HA 내부에서 자연어 기반의 실시간 제어 및 질의 응답** 기능을 완벽하게 구현합니다.

* **Gemini 통합의 역할:** "말로 기기 제어" (e.g., "침실 불 켜줘")
* **n8n과 같은 외부 도구의 역할:** "HA 외부에 있는 데이터와 연동된 복잡한 자동화 워크플로우" (e.g., "이메일 첨부 파일을 Gemini로 요약하고, 그 요약본을 HA 알림으로 보냄")

따라서, 단순 스마트 홈 제어는 Gemini 통합만으로 충분하며, 데이터 연동이나 외부 서비스와의 복합적인 트리거가 필요한 경우에만 n8n 등의 외부 도구를 사용하는 것이 효율적입니다.