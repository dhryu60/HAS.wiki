
### 1\. 개요 및 배경

본 보고서는 Home Assistant(HA) 환경에서 단순한 IF-THEN(조건-동작) 로직을 넘어, \*\*Google Gemini (Google AI Conversation)\*\*의 \*\*추론 능력(Inference)\*\*을 활용하여 외부 상황 변화에 지능적으로 대응하는 자동화 구축 방법을 기술합니다. 이는 외부 기기나 센서가 제공하는 단순 상태 정보(JSON)를 Gemini가 상황 설명으로 변환하여 분석하고, 최적의 Home Assistant 제어 동작을 스스로 추론하여 실행하도록 하는 고급 연동 방식입니다.

### 2\. 기술 목표 및 핵심 원리

#### 2.1 목표

외부 디바이스의 상태 메시지 수신 시, HA 자동화가 Gemini에게 **상황 설명 기반의 프롬프트**를 전달하고, Gemini는 해당 상황의 **의도와 맥락**을 파악하여 HA의 서비스 호출을 명령함으로써 HA 기기를 제어합니다.

#### 2.2 핵심 원리: Conversation Process와 Templating

HA에 내장된 `conversation.process` 서비스를 사용하여 웹훅(Webhook)으로 수신된 데이터를 Gemini 대화 에이전트로 전달합니다. 이때, HA의 **템플릿(Templating)** 기능을 활용하여 단순한 상태 코드를 Gemini가 이해할 수 있는 **자연어 상황 설명**으로 변환하는 것이 핵심입니다.


<img width="724" height="479" alt="image" src="https://github.com/user-attachments/assets/ab815096-b3ce-4a50-89a4-eb94cc9b6546" />


### 3\. 구축 단계

#### 3.1. Gemini 통합 및 제어 권한 확인

이전에 설정된 **Google Generative AI Conversation** 통합이 Home Assistant의 **Assist (도우미)** 기능을 통해 제어 권한(Home Assistant Actions Tool)을 부여받았는지 반드시 확인합니다.

#### 3.2. Webhook 트리거 설정

외부 디바이스로부터 JSON 신호를 수신할 수 있도록 자동화에 웹훅 트리거를 설정합니다.

| 구성 요소 | 설정 내용 (예시) |
| :--- | :--- |
| **자동화 이름** | `Gemini_추론_요청_웹훅_처리` |
| **트리거 유형** | `웹훅 (Webhook)` |
| **웹훅 ID** | `ai_inference_trigger` |

#### 3.3. 추론 요청 문장 생성 (프롬프트 엔지니어링)

자동화의 **작업(Action)** 섹션에서 `conversation.process` 서비스를 호출하고, 웹훅으로 받은 JSON 데이터(`trigger.json`)를 참조하여 Gemini에게 전달할 **상황 문장**을 생성합니다.

**서비스 데이터 템플릿 예시:**

```yaml
service: conversation.process
data:
  text: >
    {% set status = trigger.json.status %}
    {% if status == 'cleaning_started' %}
      당신은 환경 관리자입니다. 청소 로봇이 방금 청소를 시작했습니다. 먼지 환기가 필요합니다. 창문을 모두 열어주세요.
    {% elif status == 'high_humidity_outside' %}
      당신은 에너지 관리자입니다. 외부 습도가 80% 이상입니다. 건조기가 필요합니다. 건조기를 30분 작동시키세요.
    {% else %}
      알 수 없는 외부 신호가 수신되었습니다.
    {% endif %}
```

### 4\. 작동 순서 (추론 과정)

1.  **외부 신호 발송:** 외부 디바이스가 `{"status": "cleaning_started"}` JSON을 웹훅으로 전송.
2.  **HA 문장 생성:** 자동화 템플릿은 해당 JSON을 \*\*"청소 로봇이 방금 청소를 시작했습니다. ... 창문을 모두 열어주세요."\*\*라는 문장으로 변환.
3.  **Gemini 추론:** Gemini는 이 문장과 부여받은 **'환경 관리자'** 역할을 분석하여 **'창문을 모두 열어주세요'** 명령이 Home Assistant의 `cover.open_cover` 서비스 호출과 일치함을 추론.
4.  **HA 제어 실행:** Gemini의 명령에 따라 HA가 노출된 모든 창문 엔티티에 **열림** 서비스를 실행.

### 5\. 프롬프트 엔지니어링의 중요성

이 방식의 성공 여부는 **Gemini에게 전달하는 상황 문장의 명확성**에 달려 있습니다. 단순 명령이 아닌 **역할, 목적, 근거**를 포함한 문장을 전달하여 Gemini가 오판 없이 올바른 HA 서비스를 호출하도록 유도하는 것이 중요합니다.

| 원칙 | 설명 |
| :--- | :--- |
| **역할 정의** | Gemini를 '환경 관리자', '보안 책임자' 등으로 명시하여 판단 기준을 제시. |
| **추론 근거** | 단순 명령 대신 "환기가 필요합니다", "안전이 최우선입니다"와 같은 이유를 제공하여 추론 과정에 개입. |
| **강제 실행 유도** | "반드시 다음 서비스를 실행해야 합니다"와 같은 문구로 실행력을 높임. |

### 6\. 결론

외부 상황 설명 기반 추론 제어는 Home Assistant 자동화의 지능 수준을 한 단계 높이는 방법입니다. 웹훅과 Gemini 통합의 조합은 미리 정해진 로직을 넘어, **상황에 따라 유연하게 판단하고 대응하는 스마트 홈 환경**을 구축할 수 있도록 합니다.