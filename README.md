# Enzo

**F1 25를 위한 AI 레이스 엔지니어** · [English below](#english)

Enzo는 게임의 UDP 텔레메트리를 읽고, 실제 F1 레이스 엔지니어처럼 무전으로 말해 줍니다. 타이어, 간격, 피트 전략, 날씨, 세이프티카, 손상, 페널티를 알려 주고, 핸들 버튼으로 무전을 열어 직접 물어볼 수도 있습니다.

> 비공식 팬 프로젝트입니다. Formula 1, EA/Codemasters, Google과 아무 관계가 없습니다. 자세한 내용은 [고지](#고지--notices)를 보세요.

## 주요 기능
- **무전:** 상황에 맞는 무전을 음성으로 전합니다. 영어(이탈리아 또는 영국 억양) 또는 한국어.
- **대화:** 핸들 버튼으로 무전을 열고 질문하면 Enzo가 레이스 데이터를 보고 답합니다. "5랩 뒤에 알려 줘" 같은 부탁도 기억합니다.
- **레이스 전략:** 목표에 맞춰 Plan A/B/C를 세우고, 무전으로 "Plan B"라고 하면 바꿉니다. 언더컷, 스톱 뒤 예상 순위, 날씨까지 봅니다.
- **코너 분석과 코칭:** 모든 차의 주행을 코너별로 비교해, 어느 코너에서 몇 초를 잃는지와 제동 지점이 몇 m 이르거나 늦은지 보여 줍니다. 추격전이나 방어 중, 랩타임이 떨어졌을 때는 Enzo가 먼저 무전으로 알려 줍니다.
- **24개 트랙 코너 지도:** F1 25의 모든 트랙을 공식 코너 번호로 말합니다("Turn 4에서 록업").
- **컨트롤 룸:** 브라우저 화면에서 레이스 플랜(Plan A/B/C), 라이브 타이밍, 전략, 레이스 분석, 챔피언십, 트랙 데이터, 설정을 다룹니다. 화면은 처음에 영어로 나오며, **Settings → UI language**에서 한국어로 바꿀 수 있습니다.
- **녹화와 재생:** 레이스를 녹화하고, 게임 없이 다시 재생해 볼 수 있습니다.
- **2026 Season Pack** 지원(텔레메트리 형식 2026). 이론상으로는 작동해야 하지만, 개발자가 DLC를 갖고 있지 않아 실제로 시험해 보지는 못했습니다. 문제가 있으면 [Issues](../../issues)로 알려 주세요.

## 필요한 것
- Windows 10/11 64비트
- F1 25 (PC)
- **본인의 Gemini API 키**: [Google AI Studio](https://aistudio.google.com/apikey)에서 직접 만듭니다. 만드는 방법은 [영상 가이드](https://www.youtube.com/watch?v=JdKcFCLotZY)(Google Cloud, 영어)를 보세요. 사용량과 요금은 본인 계정 기준입니다.
- 마이크(Enzo에게 말을 걸 때)

## 설치와 실행
1. [Releases](../../releases/latest)에서 `Enzo-v<버전>-win64.zip`을 받아 원하는 곳에 압축을 풉니다.
2. `Enzo.exe`를 실행합니다. 콘솔 창이 뜨고 브라우저에 컨트롤 룸(http://127.0.0.1:8765)이 열립니다.
   - "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요(서명되지 않은 프로그램이라 나오는 경고입니다).
3. 처음 실행할 때 콘솔 창에서 Gemini API 키를 묻습니다. 붙여 넣으면 이 PC에만 저장됩니다.
4. 게임의 텔레메트리 설정: UDP On, 포트 20777, 형식 2025/2026(시즌에 따라). UDP Action 1에 원하는 버튼을 할당하면 그 버튼으로 무전을 엽니다.
5. 종료: 콘솔 창을 닫거나 Ctrl+C.

게임 설정 화면과 각 탭의 사용법은 [사용 설명서](GUIDE.md)에 그림과 함께 있습니다.

## 내 파일, 업데이트, 삭제
- 설정, API 키, 녹화, 레이스 기록은 `%LOCALAPPDATA%\Enzo`에 저장됩니다.
- **업데이트:** 새 zip을 받아 프로그램 폴더만 바꾸면 됩니다. 내 파일은 그대로 남습니다.
- **삭제:** 프로그램 폴더와 `%LOCALAPPDATA%\Enzo`를 지우면 끝입니다.

## F1 서체 (선택)
컨트롤 룸은 기본으로 Windows의 Bahnschrift 서체로 보입니다. F1 중계 화면과 같은 서체로 보고 싶다면 직접 받아 넣을 수 있습니다. 서체는 Enzo에 들어 있지 않으며, 권리는 소유자에게 있습니다.
1. [이 페이지](https://imjustcreative.com/download-f1-fonts-formula-1-fonts/2025/05/16)에서 F1 Regular, F1 Torque, F1 Turbo를 받습니다.
2. 컨트롤 룸의 **설정** 탭에서 **서체 폴더 열기**를 누르면 서체 폴더(`%LOCALAPPDATA%\Enzo\fonts`)가 열립니다. 서체 파일 3개(.otf 또는 .ttf)를 그 폴더에 넣습니다. 파일 이름은 받은 그대로 두면 됩니다.
3. 브라우저에서 컨트롤 룸을 새로 고칩니다. 설정 탭에 "F1 서체 사용 중"이라고 나오면 적용된 것입니다.

## 문제 신고
[Issues](../../issues)에 남겨 주세요. Enzo 버전, 게임 버전, 텔레메트리 형식, 무슨 일이 있었는지를 적어 주시면 됩니다.
**API 키는 절대 올리지 마세요.** `%LOCALAPPDATA%\Enzo\.env` 파일도 올리면 안 됩니다.

---

<a id="english"></a>

# Enzo — AI race engineer for F1 25

Enzo reads the game's UDP telemetry and talks to you on the radio like a real F1 race engineer: tyres, gaps, pit strategy, weather, safety cars, damage, penalties. Open the radio with a wheel button and ask him anything about your race.

> An unofficial fan project, not affiliated with Formula 1, EA/Codemasters or Google. See [Notices](#고지--notices).

## Features
- **Radio calls**, spoken: English with an Italian or a British accent, or Korean.
- **Conversation**: open the radio with a wheel button and ask; Enzo answers from the race data and remembers requests like "tell me in five laps".
- **Race strategy**: Plan A/B/C built around your goal, switched by voice ("Plan B"), with undercuts, the expected position after the stops and the weather.
- **Corner analysis and coaching**: every car's laps compared corner by corner - where you lose time and how many metres earlier or later you brake. Chasing, defending or when a lap drops off, Enzo tells you on the radio.
- **Corner maps of all 24 F1 25 tracks**: corners called by their official numbers ("locking into Turn 4").
- **Control room** in your browser: race plans (Plan A/B/C), live timing, strategy, race analysis, championship, track data, settings. English or Korean screen (Settings → UI language).
- **Recording and replay** of your races, no game needed to replay.
- **2026 Season Pack** supported (telemetry format 2026). It should work in theory, but it is untested: I don't own the DLC. Please report anything odd in [Issues](../../issues).

## Requirements
- Windows 10/11, 64-bit
- F1 25 (PC)
- **Your own Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey); see [this video guide](https://www.youtube.com/watch?v=JdKcFCLotZY) (Google Cloud) for how. Usage and any charges are on your own account.
- A microphone, to talk to Enzo

## Install and run
1. Download `Enzo-v<version>-win64.zip` from [Releases](../../releases/latest) and unzip it anywhere.
2. Run `Enzo.exe`. A console window opens and the control room opens in your browser (http://127.0.0.1:8765).
   - If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the program is not code-signed).
3. On the first start Enzo asks for your Gemini API key in the console. It is kept only on this PC.
4. In the game's telemetry settings: UDP On, port 20777, format 2025/2026 (by season). Assign a button to UDP Action 1 to open the radio.
5. To quit, close the console window or press Ctrl+C.

The game's settings screens and every tab are explained with pictures in the **[user guide](GUIDE.en.md)**.

## Your files, updates, uninstalling
- Settings, the API key, recordings and race notes are kept in `%LOCALAPPDATA%\Enzo`.
- **Update:** download the new zip and replace only the program folder; your files stay.
- **Uninstall:** delete the program folder and `%LOCALAPPDATA%\Enzo`.

## F1 fonts (optional)
The control room uses Windows' Bahnschrift font. To see it in the F1 broadcast type, add the fonts yourself; they are not part of Enzo, and their rights belong to their owners.
1. Download F1 Regular, F1 Torque and F1 Turbo from [this page](https://imjustcreative.com/download-f1-fonts-formula-1-fonts/2025/05/16).
2. In the control room's **Settings** tab, press **Open the fonts folder**: it opens `%LOCALAPPDATA%\Enzo\fonts`. Put the three font files (.otf or .ttf) there, keeping the names they came with.
3. Reload the control room in your browser. The Settings tab says "Using the F1 fonts" once they are in.

## Reporting a problem
Open an [issue](../../issues) with your Enzo version, game version, telemetry format and what happened.
**Never post your API key** or the file `%LOCALAPPDATA%\Enzo\.env`.

---

## 고지 / Notices

Enzo는 비공식 팬 프로젝트이며 Formula One 그룹, Electronic Arts, Codemasters, Google과 제휴하거나 그들의 승인을 받지 않았습니다. F1, FORMULA 1, F1 25 및 관련 명칭과 표장은 각 소유자의 상표입니다. Gemini는 Google LLC의 상표입니다.

Enzo is an unofficial fan project. It is not affiliated with, endorsed by or sponsored by the Formula One group of companies, Electronic Arts, Codemasters or Google. F1, FORMULA 1, F1 25 and related names and marks are trademarks of their respective owners. Gemini is a trademark of Google LLC.

이용 조건은 [LICENSE](LICENSE)를 보세요. / Terms of use: see [LICENSE](LICENSE).
