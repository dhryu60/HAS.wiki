

**일시:** 2025년 11월 27일
**환경:** Home Assistant OS, Node-RED Add-on
**주요 이슈:** HA 서버 연결 불가(`Invalid server config`), 팔레트 내부 오류(`TypeError`), 노드 설정 문법 오류

---

## 🔴 치명적 서버 연결 실패 (Critical)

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

