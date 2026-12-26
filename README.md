<p align="center"><img src="logo/ares.svg" alt="A.R.E.S." width="460"></p>

# A.R.E.S.

**AI Race Engineering Suite: F1 25를 위한 AI 레이스 엔지니어** · [English below](#english)

A.R.E.S.는 게임의 UDP 텔레메트리를 읽고, 레이스 엔지니어 **Enzo**(이탈리아 억양)나 **Frank**(영국 억양)가 실제 F1 레이스 엔지니어처럼 무전으로 말해 줍니다. 한국어로는 Enzo가 말합니다. 프랙티스에서는 셋업을, 퀄리파잉에서는 랩과 탈락선을, 레이스에서는 타이어, 간격, 피트 전략, 날씨, 세이프티카, 손상, 페널티를 알려 주고, 핸들 버튼으로 무전을 열어 직접 물어볼 수도 있습니다.

> 비공식 팬 프로젝트입니다. Formula 1, EA/Codemasters, Google, Swofty와 아무 관계가 없습니다. 자세한 내용은 [고지](#고지--notices)를 보세요.

## 주요 기능
- **무전:** 상황에 맞는 무전을 음성으로 전합니다. 영어(이탈리아 억양의 Enzo 또는 영국 억양의 Frank) 또는 한국어(Enzo).
- **대화:** 핸들 버튼으로 무전을 열고 질문하면 엔지니어가 레이스 데이터를 보고 답합니다. "5랩 뒤에 알려 줘" 같은 부탁도 기억합니다.
- **프랙티스와 셋업:** 푸시 랩마다 랩타임과 시간을 잃은 섹터를, 개러지에 들어오면 셋업 변경의 결과를 알려 줍니다. 타이어 세트의 수명과 연료도 볼 수 있습니다. 셋업 엔지니어에게 차의 증상을 말하면 텔레메트리로 확인하고 바꿀 항목과 값을 제안합니다. 3D 차로 셋업을 봅니다.
- **퀄리파잉:** 랩마다 순위, 폴과 커트라인까지의 차이, 탈락 구간, 랩 무효, 마지막 런 시점, 아웃 랩의 간격과 타이어를 알려 줍니다. 결과 그리드는 레이스 플랜으로 넘어갑니다.
- **레이스 전략:** 목표에 맞춰 Plan A/B/C를 세우고, 무전으로 "Plan B"라고 하면 바꿉니다. 언더컷, 스톱 뒤 예상 순위, 날씨까지 봅니다. 비가 오거나 레드 플래그가 나오면 타이어를 추천하고 플랜을 다시 짭니다.
- **개인 맞춤 학습:** 내 레이스에서 타이어 마모, 연료 사용량, 피트 손실을 재서 기억하고 다음 전략에 씁니다. 달릴수록 전략이 [나에게 맞춰집니다](GUIDE.md#개인-맞춤-학습).
- **구간별 분석:** 저속·중속·고속 코너와 직선마다 원하는 드라이버나 팀과 비교하고, 왜 빠르거나 느린지 보여 줍니다.
- **코너 분석과 코칭:** 모든 차의 주행을 코너별로 비교해, 어느 코너에서 몇 초를 잃는지와 제동 지점이 몇 m 이르거나 늦은지 보여 줍니다. 추격전이나 방어 중, 랩타임이 떨어졌을 때는 엔지니어가 먼저 무전으로 알려 줍니다.
- **24개 트랙 코너 지도:** F1 25의 모든 트랙을 공식 코너 번호로 말합니다("Turn 4에서 록업").
- **컨트롤 룸:** 브라우저 화면에서 세션별 메뉴(프랙티스, 퀄리파잉, 레이스)로 라이브 타이밍, 셋업, 레이스 플랜(Plan A/B/C), 전략, 레이스 분석을 보고, 트랙 데이터와 설정을 다룹니다. 화면은 처음에 영어로 나오며, **Settings → UI language**에서 한국어로 바꿀 수 있습니다.
- **커리어:** 게임의 커리어를 저절로 따라갑니다(Swofty 필요). F1 공식 사이트처럼 레이스 결과, 드라이버·팀 순위, 참가 명단을 보고, 시즌 동안의 차 성능과 R&D도 확인합니다. 팀 로고는 직접 넣을 수 있습니다.
- **로고와 폰트 팩:** 팀 로고와 폰트가 든 zip 파일을 설정에서 한 번에 적용합니다.
- **녹화와 재생:** 세션을 녹화하고, 게임 없이 다시 재생해 볼 수 있습니다.
- **2026 Season Pack** 지원(텔레메트리 형식 2026). 이론상으로는 작동해야 하지만, 개발자가 DLC를 갖고 있지 않아 실제로 시험해 보지는 못했습니다. 문제가 있으면 [Issues](../../issues)로 알려 주세요.

## 필요한 것
- Windows 10/11 64비트
- F1 25 (PC)
- **본인의 Gemini API 키**: [Google AI Studio](https://aistudio.google.com/apikey)에서 직접 만듭니다. 만드는 방법은 [영상 가이드](https://www.youtube.com/watch?v=JdKcFCLotZY)(Google Cloud, 영어)를 보세요. 사용량과 요금은 본인 계정 기준입니다.
  - **무료 키로 충분합니다.** 구글 계정만 있으면 되고 결제 수단은 필요 없습니다. 개발자도 무료 키로 씁니다. 무료 등급에서는 Google이 보낸 내용을 서비스 개선에 쓸 수 있습니다.
- 마이크(엔지니어에게 말을 걸 때)
- [Swofty Launcher](https://launcher.swofty.net/guide/installation)(무료): 커리어 기능에 필요합니다. A.R.E.S. 폴더에 든 애드온을 설치하는 방법은 [사용 설명서](GUIDE.md#swofty로-커리어-연동하기)를 보세요. EA 앱판에서만 시험했습니다.

## 설치와 실행
1. [Releases](../../releases/latest)에서 `ARES-v<버전>-win64.zip`을 받아 원하는 곳에 압축을 풉니다.
2. `ARES.exe`를 실행합니다. 콘솔 창이 뜨고 브라우저에 컨트롤 룸(http://127.0.0.1:8765)이 열립니다.
   - "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요(서명되지 않은 프로그램이라 나오는 경고입니다).
3. 처음 실행할 때 콘솔 창에서 Gemini API 키를 묻습니다. 마우스 오른쪽 버튼을 한 번 눌러 붙여 넣고 Enter를 누르세요. 화면에 아무것도 나오지 않는 게 정상입니다. 키는 이 PC에만 저장됩니다.
4. 게임의 텔레메트리 설정: UDP On, 포트 20777, 형식 2025/2026(시즌에 따라). UDP Action 1에 원하는 버튼을 할당하면 그 버튼으로 무전을 엽니다. 게임 엔지니어와 말이 겹치지 않게 Audio Settings의 Speech를 0으로 내리기를 권장합니다.
5. 세션 전이면, 레이스라면 그리드에서 **Start Race**를 누르기 전이면 게임 어디서든(메인 메뉴, 커리어 화면, 차고) A.R.E.S.를 켜고 ▶를 누르면 됩니다.
6. 종료: 콘솔 창을 닫거나 Ctrl+C.

게임 설정 화면과 각 메뉴의 사용법은 [사용 설명서](GUIDE.md)에 그림과 함께 있습니다.

## 내 파일, 업데이트, 삭제
- 설정, API 키, 녹화, 레이스 기록은 `%LOCALAPPDATA%\ARES`에 저장됩니다.
- **업데이트:** 새 zip을 받아 프로그램 폴더만 바꾸면 됩니다. 내 파일은 그대로 남습니다. 커리어를 쓴다면 새 폴더의 애드온 파일도 Swofty에 다시 설치하세요. 이름이 Enzo였던 v0.9.0 이하에서 올라오면, 처음 실행할 때 `%LOCALAPPDATA%\Enzo` 폴더가 `%LOCALAPPDATA%\ARES`로 옮겨집니다.
- **삭제:** 프로그램 폴더와 `%LOCALAPPDATA%\ARES`를 지우면 끝입니다. 애드온은 Swofty의 Addons 화면에서 지웁니다.

## 문제 신고
[Issues](../../issues)에 남겨 주세요. A.R.E.S. 버전, 게임 버전, 텔레메트리 형식, 무슨 일이 있었는지를 적고, 설정의 **보고 파일 만들기 (zip)** 로 만든 파일을 함께 올려 주세요.
**API 키는 절대 올리지 마세요.** `%LOCALAPPDATA%\ARES\.env` 파일도 올리면 안 됩니다.

---

<a id="english"></a>

# A.R.E.S. — AI Race Engineering Suite for F1 25

A.R.E.S. reads the game's UDP telemetry, and your race engineer, **Enzo** (Italian accent) or **Frank** (British accent), talks to you on the radio like a real F1 race engineer: your setup in practice, laps and the cut-off in qualifying, and in the race tyres, gaps, pit strategy, weather, safety cars, damage, penalties. Open the radio with a wheel button and ask him anything about your race.

> An unofficial fan project, not affiliated with Formula 1, EA/Codemasters, Google or Swofty. See [Notices](#고지--notices).

## Features
- **Radio calls**, spoken: English with Enzo's Italian or Frank's British accent, or Korean (Enzo).
- **Conversation**: open the radio with a wheel button and ask; your engineer answers from the race data and remembers requests like "tell me in five laps".
- **Practice and setups**: the lap time and the sector that cost time after each push lap, and what a setup change did when you come into the garage. The life of your tyre sets and the fuel, too. Tell the setup engineer what the car is doing: he checks it in the telemetry and suggests what to change and to what. Your setup on a 3D car.
- **Qualifying**: position, gap to pole and to the cut-off after every lap, the drop zone, deleted laps, when to go out for the last run, traffic and tyres on the out lap. The grid goes into the race plan.
- **Race strategy**: Plan A/B/C built around your goal, switched by voice ("Plan B"), with undercuts, the expected position after the stops and the weather. In the rain or after a red flag he recommends the tyres and makes the plan again.
- **It learns from you**: your tyre wear, fuel use and pit loss are measured in your own races, remembered and used for the next strategy. The more you race, [the better it fits you](GUIDE.en.md#it-learns-from-you).
- **Section analysis**: slow, medium and fast corners and straights against any driver or team, and why they are quicker or slower.
- **Corner analysis and coaching**: every car's laps compared corner by corner - where you lose time and how many metres earlier or later you brake. Chasing, defending or when a lap drops off, your engineer tells you on the radio.
- **Corner maps of all 24 F1 25 tracks**: corners called by their official numbers ("locking into Turn 4").
- **Control room** in your browser, with menus by session (practice, qualifying, race): live timing, setup, race plans (Plan A/B/C), strategy, race analysis, plus track data and settings. English or Korean screen (Settings → UI language).
- **Career**: follows your career in the game by itself (needs Swofty). Race results, drivers' and teams' standings and the entry list, laid out like the official F1 results pages, plus the cars' performance over the season and R&D. Add your own team logos.
- **Logo and font packs**: add team logos and fonts from one zip file in the settings.
- **Recording and replay** of your sessions, no game needed to replay.
- **2026 Season Pack** supported (telemetry format 2026). It should work in theory, but it is untested: I don't own the DLC. Please report anything odd in [Issues](../../issues).

## Requirements
- Windows 10/11, 64-bit
- F1 25 (PC)
- **Your own Gemini API key** from [Google AI Studio](https://aistudio.google.com/apikey); see [this video guide](https://www.youtube.com/watch?v=JdKcFCLotZY) (Google Cloud) for how. Usage and any charges are on your own account.
  - **A free key is enough:** just a Google account, no payment method. The developer uses a free key too. On the free tier, Google may use what is sent to improve its services.
- A microphone, to talk to your engineer
- [Swofty Launcher](https://launcher.swofty.net/guide/installation) (free) for the career features. The add-on is in the A.R.E.S. folder; see the [user guide](GUIDE.en.md#linking-a-career-with-swofty) for how to install it. Tested with the EA app version only.

## Install and run
1. Download `ARES-v<version>-win64.zip` from [Releases](../../releases/latest) and unzip it anywhere.
2. Run `ARES.exe`. A console window opens and the control room opens in your browser (http://127.0.0.1:8765).
   - If Windows shows "Windows protected your PC", choose **More info → Run anyway** (the program is not code-signed).
3. On the first start A.R.E.S. asks for your Gemini API key in the console. Right-click once to paste it and press Enter; nothing shows when you paste, and that is normal. The key is kept only on this PC.
4. In the game's telemetry settings: UDP On, port 20777, format 2025/2026 (by season). Assign a button to UDP Action 1 to open the radio. We recommend turning Speech down to 0 in Audio Settings, so the game's engineer does not talk over yours.
5. Start A.R.E.S. and press ▶ any time before the session (for a race, before you press **Start Race** on the grid), wherever you are in the game (main menu, career screen, garage).
6. To quit, close the console window or press Ctrl+C.

The game's settings screens and every menu are explained with pictures in the **[user guide](GUIDE.en.md)**.

## Your files, updates, uninstalling
- Settings, the API key, recordings and race notes are kept in `%LOCALAPPDATA%\ARES`.
- **Update:** download the new zip and replace only the program folder; your files stay. If you use careers, install the new folder's add-on file in Swofty again, too. Coming from v0.9.0 or earlier (when it was called Enzo), the first start moves `%LOCALAPPDATA%\Enzo` to `%LOCALAPPDATA%\ARES`.
- **Uninstall:** delete the program folder and `%LOCALAPPDATA%\ARES`. Remove the add-on on Swofty's Addons page.

## Reporting a problem
Open an [issue](../../issues) with your A.R.E.S. version, game version, telemetry format and what happened, and attach the file made with **Make report file (zip)** in Settings.
**Never post your API key** or the file `%LOCALAPPDATA%\ARES\.env`.

---

## 고지 / Notices

A.R.E.S.는 비공식 팬 프로젝트이며 Formula One 그룹, Electronic Arts, Codemasters, Google, Swofty와 제휴하거나 그들의 승인을 받지 않았습니다. F1, FORMULA 1, F1 25 및 관련 명칭과 표장은 각 소유자의 상표입니다. Gemini는 Google LLC의 상표입니다.

A.R.E.S. is an unofficial fan project. It is not affiliated with, endorsed by or sponsored by the Formula One group of companies, Electronic Arts, Codemasters, Google or Swofty. F1, FORMULA 1, F1 25 and related names and marks are trademarks of their respective owners. Gemini is a trademark of Google LLC.

셋업 화면의 3D 차는 Qvist_designs의 ["F1 2026 concept (polygon model)"](https://sketchfab.com/Qvist_Designs)(CC BY 4.0, https://creativecommons.org/licenses/by/4.0/)을 셋업 부품으로 나누고 단순하게 고친 것입니다. 다른 오픈 소스 고지는 프로그램 폴더의 `THIRD-PARTY-NOTICES.txt`에 있습니다.

The setup screen's 3D car is based on ["F1 2026 concept (polygon model)"](https://sketchfab.com/Qvist_Designs) by Qvist_designs, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); it was split into the setup's parts and simplified. Other open-source notices are in `THIRD-PARTY-NOTICES.txt` in the program folder.

이용 조건은 [LICENSE](LICENSE)를 보세요. / Terms of use: see [LICENSE](LICENSE).
