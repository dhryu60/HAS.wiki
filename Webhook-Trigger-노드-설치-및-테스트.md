

## 🛠️ n8n 워크플로우: Webhook Trigger 노드 설정 및 테스트 가이드

이 단계는 n8n 워크플로우가 외부 시스템(예: PowerShell, 메신저)으로부터 사용자 명령을 JSON 형태로 수신하는지 확인하는 과정입니다.

### 1단계: Webhook Trigger 노드 추가 및 설정

1.  **새 워크플로우 생성:** n8n 웹 인터페이스에 접속하여 새 워크플로우를 생성합니다.
2.  **노드 추가:** 좌측 패널에서 `Triggers` 아래 **`Webhook`** 노드를 찾아 캔버스에 추가합니다.
3.  **노드 설정:** `Webhook Trigger` 노드를 클릭하고 우측 설정 패널에서 다음을 설정합니다.
      * **Path:** `command`를 입력합니다. (이것이 URL 경로가 됩니다.)
      * **Authentication:** `None` (기본값)을 유지합니다.
4.  **Webhook URL 확인:** 설정 패널 상단에 표시된 \*\*`Webhook URL`\*\*을 복사해 둡니다.

### 2단계: 워크플로우 활성화 및 Webhook 대기

1.  **워크플로우 활성화:** n8n 워크플로우 캔버스 **우측 상단**의 `Activate` 토글 버튼을 **'켜기(Active)'** 상태로 변경합니다.
      * *Tip: `Execute Workflow` 버튼은 전체 워크플로우를 테스트하는 것이므로, 이 단계에서는 **Active** 상태만 확인합니다.*
2.  **노드 대기:** Webhook Trigger 노드가 외부 요청을 대기하기 시작합니다.

### 3단계: PowerShell에서 POST 요청 보내기 (테스트 실행)

이 단계는 PowerShell에서 Webhook URL로 JSON 데이터를 포함하는 POST 요청을 보내는 과정입니다.

1.  **PowerShell 명령어 실행:** 이전에 성공적으로 사용했던 `Invoke-RestMethod` 명령어를 사용하여 요청을 보냅니다.

      * `$uri` 값은 1단계에서 복사한 **실제 Webhook URL**로 대체해야 합니다.

    <!-- end list -->

    ```powershell
    # 1. 보낼 JSON 데이터를 변수에 저장
    $body = '{"command": "침실 조명을 켜줘"}'

    # 2. Webhook URL을 변수에 저장 (실제 n8n URL로 변경해야 함)
    $uri = "http://localhost:5678/webhook/command"

    # 3. POST 요청 실행
    Invoke-RestMethod -Method POST -Uri $uri -ContentType 'application/json' -Body $body
    ```

2.  **성공 응답 확인:** 요청이 성공적으로 전송되면 PowerShell 터미널에 **`Workflow was started`** 메시지가 출력됩니다.

### 4단계: n8n에서 수신 데이터 확인

1.  n8n 인터페이스로 돌아갑니다.
2.  **실행 기록 확인:** 우측 패널 상단의 **`Executions`** 탭을 클릭하여 방금 시작된 **가장 최근의 실행 기록**을 선택합니다.
3.  **데이터 출력 확인:**
      * 워크플로우 캔버스에서 **`Webhook Trigger` 노드**를 클릭합니다.
      * 우측 노드 패널 상단의 **`Output` 탭**을 클릭합니다.
      * `Output` 탭에서 전송한 JSON 데이터가 `body` 섹션에 포함되어 있는지 확인합니다. (예: `"body": {"command": "???"}` 또는 `"body": {"command": "침실 조명을 켜줘"}`)

<img width="1908" height="965" alt="image" src="https://github.com/user-attachments/assets/05881977-f1ea-4f9e-bf83-c0aadb4425c9" />


-----

**Webhook Trigger 노드 설정 및 데이터 수신이 성공적으로 확인되었습니다.** 이제 다음 노드인 **Gemini LLM 노드**로 넘어갈 준비가 완료되었습니다.