# Weather MCP Server

Claude Desktop에서 자연어로 미국 날씨를 조회할 수 있는 MCP 서버입니다.

## 개요

이 문서를 따라하면 다음을 할 수 있습니다:

- Claude Desktop에 날씨 조회 기능을 추가할 수 있습니다
- "What's the weather in Sacramento?"처럼 자연어로 질문하면 실시간 날씨 예보를 받을 수 있습니다
- 미국 50개 주의 기상 경보를 조회할 수 있습니다

소요 시간은 약 10분이며, API 키 없이 바로 사용할 수 있습니다.

![날씨 예보 응답 화면](./weather/docs/images/forecast-result.png)
<!-- 위 이미지: "What's the weather in Sacramento?" 질문과 Claude의 날씨 예보 응답 스크린샷 -->

---

## 사전 요구사항

| 항목 | 버전 | 설치 링크 |
|------|------|-----------|
| macOS | Apple Silicon / Intel | - |
| Python | 3.12 이상 | `uv python install 3.12` |
| uv | 최신 | [설치 가이드](https://docs.astral.sh/uv/) |
| Claude Desktop | 최신 | [다운로드](https://claude.ai/download) |

uv가 없다면 먼저 설치합니다:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 서버 설치

### 프로젝트 클론 및 의존성 설치

```bash
git clone https://github.com/hooni0918/MCP-server.git
cd MCP-server/weather

uv venv --python 3.12
source .venv/bin/activate
uv add "mcp[cli]" httpx
```

### 서버 실행 확인

```bash
uv run weather.py
```

아무 출력 없이 커서가 대기 상태로 들어가면 정상입니다. `Ctrl+C`로 종료합니다.

![서버 실행 화면](./weather/docs/images/server-running.png)
<!-- 위 이미지: 터미널에서 uv run weather.py 실행 후 대기 상태 스크린샷 -->

---

## Claude Desktop 연동

### 1. uv 절대 경로 확인

```bash
which uv
# 예: /Users/username/.local/bin/uv
```

### 2. 설정 파일 편집

```bash
nano ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

아래 내용을 입력합니다. `command`와 `--directory` 값을 본인 환경에 맞게 수정하세요.

```json
{
  "mcpServers": {
    "weather": {
      "command": "/Users/username/.local/bin/uv",
      "args": [
        "--directory",
        "/absolute/path/to/MCP-server/weather",
        "run",
        "weather.py"
      ]
    }
  }
}
```

### 3. Claude Desktop 재시작

`Cmd+Q`로 완전 종료한 뒤 다시 실행합니다.

### 4. 연결 확인

대화창 하단 커넥터 메뉴에서 **weather** 서버가 활성화되어 있는지 확인합니다.

![커넥터 메뉴에서 weather 서버 확인](./weather/docs/images/connector-menu.png)
<!-- 위 이미지: Claude Desktop 커넥터 메뉴에 weather가 토글 ON 되어 있는 스크린샷 -->

---

## 사용 방법

서버가 연결되면 Claude Desktop 대화창에서 자연어로 질문합니다.

### 날씨 예보 조회

```
What's the weather in Sacramento?
```

Claude가 `get_forecast` 도구를 자동 호출하여 위치 기반 날씨 예보를 반환합니다.

**응답 예시:**

```
Today:
Temperature: 58°F
Wind: 10 mph SE
Forecast: Rainy day ahead - showers and thunderstorms...
```

### 기상 경보 조회

```
What are the active weather alerts in Texas?
```

Claude가 `get_alerts` 도구를 자동 호출하여 해당 주의 활성 경보를 반환합니다.

![기상 경보 응답 화면](./weather/docs/images/alerts-result.png)
<!-- 위 이미지: 기상 경보 조회 결과 스크린샷 -->

**응답 예시:**

```
Event: Winter Storm Warning
Area: Northern California
Severity: Severe
Description: Heavy snow expected above 3000 feet...
Instructions: Travel should be restricted to emergencies only.
```

---

## 제공 도구 목록

| Tool | 설명 | 파라미터 |
|------|------|----------|
| `get_forecast` | 위도/경도 기반 날씨 예보 (최대 5개 기간) | `latitude: float`, `longitude: float` |
| `get_alerts` | 미국 주별 활성 기상 경보 | `state: str` (2글자 주 코드, 예: CA, TX) |

두 도구 모두 [NWS API](https://www.weather.gov/documentation/services-web-api)(미국 국립기상청)를 사용하며, 미국 내 위치만 지원합니다.

---

## 트러블슈팅

### Python 버전이 맞지 않는 경우

```
Because the requested Python version (>=3.9) does not satisfy Python>=3.10
```

`pyproject.toml`의 `requires-python`과 `.python-version`을 3.12로 맞춥니다:

```bash
uv python pin 3.12
```

### Claude Desktop에서 uv를 찾지 못하는 경우

로그에 `spawn uv ENOENT`가 나오면 `claude_desktop_config.json`의 `command`를 절대 경로로 지정합니다:

```bash
which uv
# 출력된 경로를 command 값에 사용
```

### 서버 연결 상태 확인

```bash
tail -n 30 ~/Library/Logs/Claude/mcp*.log
```

---

## 프로젝트 구조

```
MCP-server/
├── README.md               # 이 문서
└── weather/
    ├── weather.py           # MCP 서버 메인 코드 (도구 정의 + 실행)
    ├── pyproject.toml       # 의존성: mcp[cli], httpx
    ├── .python-version      # Python 3.12
    └── uv.lock              # 의존성 잠금 파일
```

**기술 스택:** Python 3.12 / MCP SDK / httpx / uv / NWS API

---

## 참고 자료

- [Model Context Protocol 공식 문서](https://modelcontextprotocol.io)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [NWS API 문서](https://www.weather.gov/documentation/services-web-api)
- [uv 공식 문서](https://docs.astral.sh/uv/)

---

## 라이선스

MIT License
