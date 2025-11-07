
**윈도우 + WSL2(Ubuntu-24.04) + Docker Desktop + n8n(docker-compose)** 환경에서,
PC를 껐다 켠 뒤 **항상 같은 순서로** n8n을 재가동하는 “체크리스트 문서”를 드립니다.
(복붙 가능한 명령 포함)

# 0. 사전 조건(한 번만 설정)

* **Docker Desktop** 설치 및 로그인(선택)
* Docker Desktop → **Settings → Resources → WSL Integration**

  * **Enable integration with my default WSL distro** 체크
  * **Ubuntu-24.04 = On** → **Apply & Restart**
* n8n 프로젝트 폴더: `~/n8n-ha` (WSL 우분투 홈에 존재)

---

# 1. 재부팅 후 “항상” 이 순서로 시작

## 1) Docker Desktop 실행

* 시작 메뉴에서 **Docker Desktop** 실행 (고래 아이콘이 **Engine running** 될 때까지 대기)
* PowerShell로 실행해도 됨:

```powershell
Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"
```

## 2) 도커 엔진/컨텍스트 확인

```powershell
docker context use desktop-linux
docker version
```

* 오류 없이 버전이 뜨면 OK (엔진 미기동이면 잠시 후 재시도)

## 3A) PowerShell에서 바로 n8n 폴더로 진입(WSL 경로)

```powershell
cd "\\wsl$\Ubuntu-24.04\home\dhryu\n8n-ha"
```

또는,

## 3B) WSL(우분투) 셸에 들어가서 실행

```powershell
wsl -d Ubuntu-24.04
cd ~/n8n-ha
```

## 4) n8n 컨테이너 기동/확인

> 보통 재부팅 후 컨테이너가 꺼져 있으니 **up -d**로 올립니다.

```powershell
docker compose up -d          # 백그라운드 기동
docker compose ps             # 상태 확인 (n8n-ha-n8n-1 Up ...)
```

## 5) 헬스 체크

```powershell
# PowerShell은 curl.exe 사용 권장
curl.exe -i http://127.0.0.1:5678/healthz
```

* 응답 본문: `{"status":"ok"}` 이면 정상

## 6) 웹 UI 접속

* 브라우저에서: `http://localhost:5678`

## 7) 웹훅 핑(선택)

```powershell
curl.exe -i "http://127.0.0.1:5678/webhook/zz-proof-9f3c" -H "Content-Type: application/json" -d "{\"ping\":true}"
```

* onReceived(Immediately) 모드면 **고정 응답** 또는 설정한 **Raw Body**가 내려옵니다.
* 메인 플로우는 **Respond to Webhook 노드 방식** 추천.

---

# 2. 자주 쓰는 운영 명령 묶음

## 재시작 / 중지 / 로그

```powershell
docker compose restart           # 전체 재시작
docker compose restart n8n       # n8n만 재시작
docker compose stop              # 중지
docker compose down              # 중지 + 네트워크 정리
docker logs -f n8n-ha-n8n-1      # 실시간 로그
```

## 환경변수(.env) 수정 후 반영

```powershell
docker compose down
docker compose up -d
```

## 이미지 업데이트까지

```powershell
docker compose pull
docker compose up -d
```

---

# 3. 문제 발생 시 빠른 진단

* **docker 명령이 연결 실패**
  → Docker Desktop이 꺼져 있음 → 실행 후 **Engine running**까지 대기
  → `docker context use desktop-linux` 재지정
* **/webhook 404**
  → 해당 워크플로 **Activate**(초록) 필요 or URL 오타
* **응답이 `lastNode`(8바이트)**
  → Respond=Last node인데 마지막 노드 출력 없음 → **Respond to Webhook** 방식으로
* **`{"message":"Workflow was started"}`만 보임**
  → onReceived(Immediately) 모드 → 본문을 받으려면 Respond 방식으로
* **경로 충돌**
  → 같은 `path`를 쓰는 다른 워크플로를 **Deactivate/Archive**
* **HA 호출 401/403**
  → `HA_TOKEN`/`HA_URL` 점검 (컨테이너에서 IP 직통 권장)

---

# 4. “켜질 때 자동으로 올라오게” 설정(선택)

## A) docker-compose에 재시작 정책 추가

`docker-compose.yml`의 n8n 서비스에:

```yaml
restart: unless-stopped
```

* Docker 엔진이 살아날 때 컨테이너 자동 재기동

## B) Docker Desktop 자동 시작

* Docker Desktop → Settings → **General → Start Docker Desktop when you log in** 체크

> 위 두 가지를 함께 쓰면, 로그인 후 자동으로 도커 엔진과 n8n 컨테이너가 올라옵니다(몇십 초 지연될 수 있음).

---

# 5. 요약 체크리스트 (아주 짧게)

1. **Docker Desktop 실행** → Engine running 대기
2. **docker context use desktop-linux**
3. **n8n 폴더 이동** → `\\wsl$\Ubuntu-24.04\home\dhryu\n8n-ha`
4. **docker compose up -d** → **ps**로 확인
5. **curl.exe [http://127.0.0.1:5678/healthz](http://127.0.0.1:5678/healthz)** → `{"status":"ok"}`

