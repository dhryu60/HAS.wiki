
이 문서는 외부 AI 카메라가 감지한 ADL(일상생활활동) 정보를 바탕으로, Google Gemini(LLM)가 상황을 추론하고 Home Assistant(HA) 기기를 제어하는 자동화 시스템 구축 과정을 다룬다.

단순한 `If-Then` 자동화가 아니라, AI가 \*\*"식사 중인데 비가 오니 분위기 있는 조명을 켜자"\*\*와 같은 복합적인 추론을 수행하도록 Node-RED와 연동하는 것이 핵심이다.

## 1\. 사전 준비 (Prerequisites)

  * Home Assistant (HA) 설치 완료
  * HA에 **Google Generative AI** 통합 구성요소 설치 완료 (Gemini 연동)
  * **Node-RED** 애드온 설치 완료

-----

## 2\. Node-RED 실행 오류 해결 (SSL 설정)

Node-RED 설치 후 `Start`를 눌러도 실행되지 않고 바로 꺼진다면, **SSL 인증서 설정** 문제다. 내부망에서만 사용한다면 SSL을 끄는 것이 가장 빠르다.

**증상:** 로그에 `FATAL: SSL has been enabled... certfile does not exist` 에러 발생.

**해결 방법:**

1.  Node-RED 애드온 설정(Configuration) 탭으로 이동.
2.  `ssl` 옵션을 \*\*`false`\*\*로 변경.
3.  `require_ssl` 옵션을 \*\*`false`\*\*로 변경.
4.  `credential_secret`에 임의의 비밀번호 입력 (필수).
5.  재시작 후 우측 상단 `Web UI` 접속.

<img width="795" height="456" alt="image" src="https://github.com/user-attachments/assets/2de10b25-0a5c-4454-aa95-c85717c0b8f2" />


-----

## 3\. 전체 흐름도 (Flow Architecture)

우리가 구현할 흐름은 다음과 같다.

1.  **Input:** ADL 센서 감지 (Trigger)
2.  **Prompt:** 상황 정보(시간, 날씨, 행동)를 모아 프롬프트 생성 (Function)
3.  **LLM:** Gemini에게 JSON 형식으로 답변 요청 (Action)
4.  **Parse:** 응답받은 텍스트를 JSON 객체로 변환 (Function)
5.  **Switch:** `light_action` 값에 따라 분기 (Switch)
6.  **Output:** 실제 조명 제어 및 TTS 송출 (Action)

-----

## 4\. 핵심 노드 설정 및 트러블슈팅

### 4.1. Gemini 호출 노드 설정 (가장 중요)

가장 많은 에러(`InputError`, `Invalid JSON`)가 발생하는 구간이다. **`agent_id` 확인**과 **데이터 타입 설정**이 핵심이다.

**1. 진짜 Agent ID 찾기:**
통합 구성요소 이름(`google_generative_ai`)과 실제 내부 ID는 다르다.

  * HA 개발자 도구 \> 동작(Actions) \> `conversation.process` 검색.
  * YAML 모드로 전환하여 `agent_id` 복사. (예: `conversation.google_ai_conversation`)

**2. Node-RED 설정 (Action Node):**

  * **Action:** `conversation.process`
  * **Data 필드 타입:** 반드시 **`J: Expression` (JSONata)** 으로 설정해야 한다. (일반 JSON 아님)

**Data 입력 코드:**

```jsonata
{
    "text": msg.payload,
    "agent_id": "conversation.google_ai_conversation"
}
```

*(주의: `agent_id`는 본인의 HA 환경에 맞게 수정)*


<img width="1165" height="402" alt="image" src="https://github.com/user-attachments/assets/3020ab1d-b351-4e62-b1e7-fb937d056030" />


### 4.2. 응답 파싱 및 에러 방지 (Function Node)

Gemini가 가끔 마크다운(` ```json `)을 붙여서 답하거나, 질문을 그대로 반사(Echo)하는 경우가 있다. 이를 방지하는 파싱 코드다.

**Javascript 코드 (Function Node):**

````javascript
// 응답 위치 찾기 (msg.response 또는 msg.payload)
let responseObj = msg.response || msg.payload;
let responseText = null;

try {
    // 1. HA Conversation 표준 응답 경로
    if (responseObj.response && responseObj.response.speech) {
        responseText = responseObj.response.speech.plain.speech;
    } 
    // 2. 단순 문자열 응답일 경우
    else if (typeof responseObj === 'string') {
        // 질문이 그대로 돌아온 경우(Echo) 필터링
        if (responseObj.includes("너는 스마트홈 AI 비서야")) {
             node.error("Gemini 질문 반사 오류. Action 노드의 Output 설정을 확인하세요.", msg);
             return null;
        }
        responseText = responseObj;
    }
} catch (e) {
    node.error("데이터 경로 에러: " + e.message, msg);
    return null;
}

if (!responseText) return null;

// 3. 마크다운 제거 및 JSON 파싱
responseText = responseText.replace(/```json/g, "").replace(/```/g, "").trim();

try {
    msg.payload = JSON.parse(responseText);
    return msg;
} catch (e) {
    node.error("JSON 파싱 실패: " + responseText, msg);
    return null;
}
````

<img width="324" height="382" alt="image" src="https://github.com/user-attachments/assets/be95405a-62ae-4f3c-9e1d-1646ada7c1f6" />



### 4.3. 실제 기기 제어 (Action Node Target 설정)

Node-RED 최신 버전에서는 Entity ID 입력란이 사라지고 **Targets** 박스가 생겼다.

  * **해결:** `Targets` 박스 안의 **`+ add entity`** 버튼을 눌러 제어할 기기(조명, 스피커)를 검색해서 추가한다.

-----

## 5\. 최종 완성 Flow 코드 (Import용)

아래 코드를 Node-RED 메뉴 \> Import \> Clipboard에 붙여넣으면 위에서 설명한 모든 설정이 적용된 플로우가 생성된다. (**단, 본인의 조명/스피커 Entity ID는 다시 설정해야 함**)

````json
[
    {
        "id": "trigger_node",
        "type": "inject",
        "z": "flow_gemini_adl",
        "name": "ADL 감지 (Trigger)",
        "props": [{"p": "payload"}],
        "repeat": "",
        "crontab": "",
        "once": false,
        "topic": "",
        "x": 140,
        "y": 160,
        "wires": [["prompt_node"]]
    },
    {
        "id": "prompt_node",
        "type": "function",
        "z": "flow_gemini_adl",
        "name": "1. 프롬프트 생성",
        "func": "// 실제로는 센서값을 받아와야 함\nconst context = {\n    activity: \"식사(Eating)\",\n    time: \"09:00\",\n    weather: \"비\"\n};\n\nmsg.payload = `\n역할: 너는 스마트홈 AI야.\n상황: 사용자 ${context.activity} 중. 시간 ${context.time}, 날씨 ${context.weather}.\n임무: 아래 JSON 포맷으로만 답해.\n{\n  \"reason\": \"이유\",\n  \"light_action\": \"on/off\",\n  \"light_brightness\": 50,\n  \"tts_message\": \"한글 멘트\"\n}\n`;\nreturn msg;",
        "outputs": 1,
        "x": 350,
        "y": 160,
        "wires": [["gemini_action_node"]]
    },
    {
        "id": "gemini_action_node",
        "type": "api-call-service",
        "z": "flow_gemini_adl",
        "name": "2. Gemini 호출",
        "server": "",
        "version": 5,
        "domain": "conversation",
        "service": "process",
        "data": "{\n    \"text\": msg.payload,\n    \"agent_id\": \"conversation.google_ai_conversation\"\n}",
        "dataType": "jsonata",
        "outputProperties": [{"property": "response", "propertyType": "msg", "value": "", "valueType": "results"}],
        "x": 560,
        "y": 160,
        "wires": [["parsing_node"]]
    },
    {
        "id": "parsing_node",
        "type": "function",
        "z": "flow_gemini_adl",
        "name": "3. JSON 파싱",
        "func": "let responseObj = msg.response || msg.payload;\nlet responseText = null;\n\ntry {\n    if (responseObj.response && responseObj.response.speech) {\n        responseText = responseObj.response.speech.plain.speech;\n    } else if (typeof responseObj === 'string') {\n        responseText = responseObj;\n    }\n} catch (e) {}\n\nif (!responseText) return null;\n\nresponseText = responseText.replace(/```json/g, \"\").replace(/```/g, \"\").trim();\nmsg.payload = JSON.parse(responseText);\nreturn msg;",
        "outputs": 1,
        "x": 770,
        "y": 160,
        "wires": [["switch_node", "debug_node"]]
    },
    {
        "id": "switch_node",
        "type": "switch",
        "z": "flow_gemini_adl",
        "name": "조명 판단",
        "property": "payload.light_action",
        "propertyType": "msg",
        "rules": [{"t": "eq", "v": "on", "vt": "str"}, {"t": "eq", "v": "off", "vt": "str"}],
        "outputs": 2,
        "x": 960,
        "y": 160,
        "wires": [["light_on"], ["light_off"]]
    },
    {
        "id": "light_on",
        "type": "api-call-service",
        "z": "flow_gemini_adl",
        "name": "조명 켜기",
        "domain": "light",
        "service": "turn_on",
        "data": "{\"brightness_pct\": msg.payload.light_brightness}",
        "dataType": "jsonata",
        "x": 1150,
        "y": 120,
        "wires": [["tts_speak"]]
    },
    {
        "id": "light_off",
        "type": "api-call-service",
        "z": "flow_gemini_adl",
        "name": "조명 끄기",
        "domain": "light",
        "service": "turn_off",
        "data": "",
        "dataType": "jsonata",
        "x": 1150,
        "y": 200,
        "wires": [["tts_speak"]]
    },
    {
        "id": "tts_speak",
        "type": "api-call-service",
        "z": "flow_gemini_adl",
        "name": "TTS 말하기",
        "domain": "tts",
        "service": "speak",
        "data": "{\"message\": msg.payload.tts_message}",
        "dataType": "jsonata",
        "x": 1350,
        "y": 160,
        "wires": []
    },
    {
        "id": "debug_node",
        "type": "debug",
        "z": "flow_gemini_adl",
        "name": "결과 확인",
        "active": true,
        "console": false,
        "complete": "payload",
        "x": 960,
        "y": 80,
        "wires": []
    }
]
````

<img width="1491" height="674" alt="image" src="https://github.com/user-attachments/assets/298c2c8a-300a-4b6f-955a-9069faf83e05" />


## 6\. 결론

Home Assistant 자체 자동화(YAML)보다 **Node-RED를 사용하는 것이 Gemini 통합에 훨씬 유리**하다. 특히 복잡한 프롬프트를 구성하고, AI가 내뱉는 비정형 텍스트를 정형 데이터(JSON)로 변환하여 제어하는 과정에서 Node-RED의 강력함이 발휘된다.

이제 AI 카메라는 "보기"만 하고, Gemini는 "생각"을 하고, Node-RED는 "행동"을 하는 완벽한 스마트홈 파이프라인이 구축되었다.