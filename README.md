# HenLab Meter HUD

Codex, Claude Code, Google Antigravity를 **얼마나 썼고 한도가 얼마나 남았는지** 보여 주는 Windows용 작은 창입니다. 다른 창 위에 항상 떠 있습니다.

> 시험 버전입니다. 무료로 쓸 수 있지만 재배포와 수정은 할 수 없습니다. [사용 조건](LICENSE.txt)을 확인하세요.
>
> OpenAI, Anthropic, Google과 관계없는 비공식 프로그램입니다.

## 필요한 것

- Windows 64비트
- 보고 싶은 AI: 이 PC에서 사용한 기록이 있어야 합니다.
- 설치할 때 인터넷 연결: 화면을 그리는 Microsoft WebView2가 없으면 자동으로 설치합니다.

| AI | 토큰 사용량 | 남은 한도 |
|---|---|---|
| Codex | 이 PC의 사용 기록 | 이 PC의 사용 기록 |
| Claude Code | 이 PC의 사용 기록 | Claude CLI 설치와 로그인 필요 |
| Antigravity | 이 PC의 사용 기록 | Antigravity CLI(`agy`) 설치와 로그인 필요 |

## 설치

1. 이 페이지의 **Releases**에서 `setup.exe`로 끝나는 파일을 받습니다.
2. 파일을 실행합니다.
3. 시작 메뉴에서 **HenLab Meter HUD**를 엽니다.

아직 디지털 서명이 없어 Windows가 경고하거나 실행을 막을 수 있습니다. HenLab 저장소에서 직접 받은 파일인지 먼저 확인하세요.

새 버전은 HUD를 종료하고 새 설치 파일을 실행하면 됩니다. 자동 업데이트는 없습니다.

## 사용법

| 하고 싶은 것 | 방법 |
|---|---|
| 창 옮기기 | 위쪽 제목 부분을 끌기 |
| 바로 새로 고치기 | 둥근 화살표 누르기 |
| 작게 / 크게 보기 | 화살표 두 개 모양 누르기 |
| 숨기기 | `–` 누르기 |
| 다시 보기 | 작업 표시줄 오른쪽의 HUD 아이콘 누르기 |
| 종료 | HUD 아이콘을 오른쪽 클릭하고 **종료** |

**톱니바퀴**를 누르면 설정이 열립니다. 표시할 AI, 최근 14일 그래프, 시작 시 실행을 고를 수 있습니다. Antigravity는 처음에 꺼져 있습니다.

화면은 1분마다 갱신됩니다. Claude와 Antigravity 한도는 5분마다 다시 확인합니다.

## 한도가 안 보일 때

**Claude**

1. Claude CLI를 설치합니다.
2. HUD의 **Claude 로그인**을 누르거나, 터미널에서 `claude auth login`을 실행합니다.

Claude 데스크톱 앱에 로그인해도 HUD에는 적용되지 않습니다.

**Antigravity**

1. Antigravity CLI를 설치합니다.
2. 터미널에서 `agy`를 실행해 로그인합니다.
3. HUD 설정에서 **Antigravity**를 켭니다.

**Codex**

Codex를 한 번 사용하면 기록에서 한도를 읽습니다. 초기화 시각이 지난 한도는 다음에 쓸 때까지 0%로 보입니다.

## 알아둘 점

- **이 PC의 토큰 사용량만** 표시합니다.
- Codex 한도는 이 PC에 남은 마지막 기록입니다. 다른 기기에서 썼다면 실제와 다를 수 있습니다.
- Antigravity의 5시간 한도는 계정에 그 한도가 있을 때만 보입니다.
- 각 AI가 기록이나 명령의 형식을 바꾸면 값이 안 보일 수 있습니다.

## 개인정보

HUD가 읽는 것

- Codex, Claude Code, Antigravity의 사용 기록 파일. 여기서 시각, AI 모델 이름, 토큰 수, 한도, 구분용 번호를 뽑아 씁니다.
- Claude CLI 로그인 파일의 요금제 이름(예: Pro)

HUD가 저장하는 것

- `%APPDATA%\HenLab Meter HUD\`에 설정, 창 위치, 위 사용량 정보와 기록 파일 경로를 저장합니다.
- **대화 내용과 로그인 정보는 저장하지 않습니다.**

HUD가 인터넷으로 보내는 것

- HUD가 직접 보내는 것은 없습니다.
- 한도를 볼 때 공식 Claude CLI와 Antigravity CLI를 실행하며, 이 프로그램들이 각 회사와 통신합니다.

## 삭제

Windows **설정 → 앱 → 설치된 앱**에서 HenLab Meter HUD를 제거합니다. 저장된 정보까지 지우려면 `%APPDATA%\HenLab Meter HUD` 폴더도 삭제하세요.

## 사용 조건과 저작권

- [사용 조건](LICENSE.txt)
- [외부 소프트웨어 저작권 안내](THIRD-PARTY-NOTICES.txt)

두 파일은 프로그램 설치 폴더에도 들어 있습니다.
