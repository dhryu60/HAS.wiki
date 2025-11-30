-----


## 1\. 개요 (Overview)

  * **시나리오명:** 미세먼지 방어 및 환기 관리
  * **목표:** 사용자가 창문을 열었을 때, 외부 미세먼지 농도를 즉시 분석하여 '나쁨' 수준일 경우 경고 알림을 보내고 공기청정기를 선제적으로 가동한다.
  * **핵심 가치:** 단순한 제어가 아닌, **외부 환경 데이터(API/센서)**와 **사용자 행동(창문 개방)**을 결합한 **예방적 AI 서비스** 구현.

<img width="816" height="536" alt="Gemini_Generated_Image_xaol2cxaol2cxaol" src="https://github.com/user-attachments/assets/49c30063-6bbe-400f-b9e8-4bbba79bf115" />

## 2\. 시스템 로직 흐름 (Logic Flow)

<img width="729" height="274" alt="image" src="https://github.com/user-attachments/assets/a1ae2a37-c34c-4821-a9ad-f007675e829e" />

1.  **감지:** 거실 창문이 열림(`on`) 상태로 변경됨을 감지.
2.  **확인:** 외부 미세먼지 센서(`input_number`)의 현재 값을 읽음.
3.  **판단:** 미세먼지 농도가 **35 µg/m³**를 초과하는지 확인.
4.  **제어 (Action):** 기준 초과 시, 공기청정기(`input_boolean`)를 즉시 **ON**.
5.  **추론 (AI):** Gemini에게 현재 상황(수치, 행동)을 전달하여 긴급 경고 메시지 생성.
6.  **알림:** 사용자 스마트폰으로 최종 경고 메시지 발송.

-----

## 3\. Node-RED 구현 상세 (Implementation Details)

### [Step 1] 트리거 및 센서 데이터 확보

**(1) 창문 상태 변경 감지 (`events: state`)**

  * **Entity:** `input_boolean.living_room_window`
  * **If State:** `is on` (창문이 열릴 때만 작동)
  * **주의사항:** `Current state equals previous state` 체크 해제 (창문이 열려있는 상태에서 다시 신호가 와도 작동하도록 설정).

<img width="365" height="679" alt="image" src="https://github.com/user-attachments/assets/255771f8-55aa-455f-bb6e-a4bb7797f8ee" />



**(2) 외부 PM25 읽기 (`current state`)**

  * **Entity:** `input_number.external_pm25`
  * **Output Properties:**
      * 변수명: `msg.external_pm25_state` (기본 `payload`와 겹치지 않게 별도 변수 사용)
      * 값: `entity state`
      * **형식:** **`as number`** (문자열 비교 오류 방지를 위해 숫자형으로 강제 변환)

<img width="735" height="532" alt="image" src="https://github.com/user-attachments/assets/22f3876e-e3e7-4ee6-9a27-aad66ab1813b" />

-----

### [Step 2] 논리 분기 및 제어

**(3) PM25 경고 조건 (`switch`)**

  * **Property:** `msg.external_pm25_state`
  * **조건:** `> 35` (35 초과 시 Port 1로 출력)
  * **주의사항:** 입력값이 반드시 **숫자(Number)** 타입이어야 정상 작동함. (Step 1에서 `as number` 설정으로 해결)

<img width="382" height="290" alt="image" src="https://github.com/user-attachments/assets/2a151735-e3b5-49d3-97d4-b7355f3534d7" />


**(4) 공청기 자동 ON (`call service`)**

  * **Domain:** `input_boolean`
  * **Service:** `turn_on`
  * **Target:** `input_boolean.air_purifier`
  * **주의사항:** **Action** 필드에 `input_boolean:turn_on`을 직접 쓰는 대신, UI 드롭다운에서 도메인과 서비스를 분리 선택해야 오류(`Invalid action format`)가 발생하지 않음.

<img width="375" height="492" alt="image" src="https://github.com/user-attachments/assets/a0f43f6a-6ecd-4a88-8b5a-1c482e3fbf53" />


-----

### [Step 3] AI 추론 및 알림

**(5) Gemini 프롬프트 생성 (`function`)**

  * 미세먼지 수치와 시스템 조치 내용을 포함한 프롬프트 작성.
  * **코드 예시:**
    ```javascript
    const pm25 = msg.external_pm25_state;
    msg.payload = `상황: 창문 열림, 외부 미세먼지 ${pm25}(나쁨). 조치: 공기청정기 가동. 지시: 창문 닫으라고 경고해.`;
    return msg;
    ```

**(6) Gemini 호출 및 텍스트 추출**

  * **Gemini 호출:** HA의 `conversation.process` 서비스 사용.
  * **텍스트 추출 (`function`):** Gemini 응답 객체(`response`)에서 순수 텍스트 경로(`response.response.text` 등)를 찾아 `msg.payload`에 재할당.

**(7) 모바일 알림 발송 (`notify`)**

  * **Service:** `notify.mobile_app_[기기명]`
  * **Data 필드:**
    ```json
    { "message": "{{payload}}", "title": "AI 집사 외출 보고" }
    ```
  * **주의사항:** Data 필드의 입력 유형을 \*\*`J: expression` (또는 템플릿 모드)\*\*로 설정해야 `{{payload}}` 변수가 텍스트로 변환되어 출력됨.

<img width="370" height="471" alt="image" src="https://github.com/user-attachments/assets/a4ef45db-de3a-434e-bd7f-2c20cf58f45e" />


-----

## 4\. 트러블슈팅 및 핵심 배움 (Key Learnings)

이번 시나리오 구축 과정에서 해결한 주요 기술적 이슈들입니다.

1.  **데이터 타입의 중요성 (String vs Number)**

      * **문제:** `switch` 노드가 `43.0 > 35` 비교를 실패함.
      * **해결:** `current state` 노드에서 데이터를 가져올 때 **`as number`** 옵션을 사용하여 문자열을 숫자로 변환함.

2.  **변수 관리 (Payload Overwriting)**

      * **문제:** PM25 값을 `msg.payload`에 저장하니, 이후 플로우에서 창문 상태(`on/off`)와 섞여 데이터가 소실됨.
      * **해결:** `msg.external_pm25_state`라는 **고유 변수명**을 사용하여 데이터 흐름을 분리함.

3.  **서비스 호출 구문 (Service Call Syntax)**

      * **문제:** `Invalid action format` 오류 발생.
      * **해결:** Node-RED 서비스 호출 노드에서는 `Domain`과 `Service`를 드롭다운 메뉴로 **명확히 분리**하고, **Target Entity**를 반드시 지정해야 함을 확인.

4.  **알림 템플릿 (Notification Template)**

      * **문제:** 알림창에 `{{payload}}`라는 글자가 그대로 뜸.
      * **해결:** `notify` 노드의 Data 필드 입력 형식을 **JSON/Template 모드**로 변경하여 변수 렌더링 활성화.

## 5\. 최종 결과 (Result)

  * **검증 완료:** 외부 미세먼지 농도 **43 µg/m³** 상황에서 창문을 열었을 때,
    1.  공기청정기가 즉시 **자동으로 켜짐**.
    2.  휴대폰으로 \*\*"창문을 즉시 닫으세요\! 외부 미세먼지 나쁨."\*\*이라는 AI 경고 메시지 수신 성공.

<img width="500" height="353" alt="image" src="https://github.com/user-attachments/assets/013718d2-740e-468a-babf-359e99037e0a" />

플로우 : [flows_미세먼지.json](https://github.com/user-attachments/files/23786649/flows_.json)
-----


