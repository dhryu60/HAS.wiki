
# 📝 [Troubleshooting Report] Node-RED & HA 연동 오류 및 해결 일지

**일시:** 2025년 11월 27일
**환경:** Home Assistant OS, Node-RED Add-on
**주요 이슈:** HA 서버 연결 불가(`Invalid server config`), 팔레트 내부 오류(`TypeError`), 노드 설정 문법 오류

---

## 🔴 Issue 1. 치명적 서버 연결 실패 (Critical)

### 1. 현상 (Symptom)
* Node-RED의 모든 Home Assistant 관련 노드(events: state, current state 등)가 작동을 멈춤.
* 디버그 창에 지속적으로 **`Error: Invalid server config`** 메시지 출력.
* 상세 오류 로그에 **`TypeError: e.ha_boolean.split is not a function`** 메시지가 확인됨.

### 2. 원인 분석 (Root Cause)
* 단순한 서버 연결 끊김이나 토큰 만료 문제가 아니었음.
* Node-RED와 HA를 연결해주는 핵심 라이브러리인 **`node-red-contrib-home-assistant-websocket` (v0.80.2)** 내부 코드의 손상 또는 버그로 인해, 설정 파일을 읽어오는 과정에서 크래시(Crash)가 발생함.

### 3. 시도했던 방법들 (Attempts)
1.  **Add-on 재시작:** Node-RED 애드온을 재부팅하여 연결 초기화 시도 $\rightarrow$ **실패** (동일 오류 지속).
2.  **액세스 토큰 재발급:** HA에서 장기 액세스 토큰(LLAT)을 새로 발급받아 수동 연결 시도 $\rightarrow$ **실패**.
3.  **서버 URL 변경:** `http://homeassistant:8123` 대신 내부 IP 주소로 직접 연결 시도 $\rightarrow$ **실패**.
4.  **자동 구성 해제:** 'Using Home Assistant Add-on' 체크 해제 후 수동 설정 시도 $\rightarrow$ **실패**.

### 4. 최종 해결 (Solution)
* **해결책:** **`node-red-contrib-home-assistant-websocket` 팔레트 업데이트 (v0.80.3)**
* **과정:**
    1.  Node-RED 메뉴 $\rightarrow$ `팔레트 관리` $\rightarrow$ `설치된 노드` 탭 진입.
    2.  `node-red-contrib-home-assistant-websocket` 모듈 검색.
    3.  **`0.80.3으로 업데이트`** 버튼 클릭하여 라이브러리 파일 덮어쓰기 수행.
* **결과:** 업데이트 후 Node-RED가 재시작되면서 `TypeError`가 사라지고 서버 연결이 즉시 복구됨.

---

## 🟠 Issue 2. 데이터 타입 및 문법 오류 (Syntax)

### 1. Change 노드 JSONata 오류
* **현상:** `Invalid JSONata expression: Attempted to invoke a non-function` 오류 발생.
* **원인:** `change` 노드의 값 설정(Set)을 **JSONata(`J:`)** 모드로 두고, JavaScript 함수인 **`Number()`**를 사용함.
* **해결:** 입력 모드를 **JSONata(`J:`)**에서 **표현식/함수(`expression` 또는 `msg`)** 모드로 변경하여 JavaScript 문법이 동작하도록 수정.

### 2. 알림 메시지 변수 미출력
* **현상:** 휴대폰 알림에 변수 값이 아닌 **`{{payload}}`** 문자열이 그대로 출력됨.
* **원인:** `notify` 노드의 `Data` 필드가 일반 문자열로 인식됨.
* **해결:** `Data` 필드의 입력 유형을 **JSON**에서 **Expression(표현식)** 모드로 변경하여 `{{ }}` 템플릿 문법이 해석되도록 수정.

### 3. Switch 노드 논리 오류
* **현상:** 미세먼지 수치가 기준치(35)를 넘었는데도 경고 포트(Port 1)로 분기되지 않음.
* **원인:** 센서에서 읽어온 값이 **문자열("43.0")**이라서 숫자 비교(> 35)가 실패함.
* **해결:** `current state` 노드의 출력 속성을 **`entity state` + `as number`**로 설정하여 원천적으로 숫자 데이터를 내보내도록 수정.

---

## 🟢 결론 및 배운 점 (Key Takeaways)

1.  **오류 로그의 중요성:** 단순한 `Invalid server config` 메시지 뒤에 숨겨진 **`TypeError... split is not a function`** 로그가 라이브러리 자체의 결함을 가리키는 결정적 단서였다.
2.  **팔레트 관리:** 연결 문제가 도저히 해결되지 않을 때는 설정 문제가 아니라 **노드 라이브러리(Palette) 자체의 버전 문제나 손상**을 의심하고 업데이트/재설치를 시도해야 한다.
3.  **데이터 타입 엄수:** Node-RED에서 `switch`나 `change` 노드를 쓸 때는 데이터가 **문자열(String)인지 숫자(Number)인지** 명확히 구분해야 로직 오류를 막을 수 있다.