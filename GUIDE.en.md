# Enzo user guide

[한국어](GUIDE.md) · [README](README.md)

1. [Game settings](#1-game-settings)
2. [First start](#2-first-start)
3. [The screen](#3-the-screen)
4. [Run](#4-run)
5. [Race plan](#5-race-plan)
6. [Live timing](#6-live-timing)
7. [Strategy](#7-strategy)
8. [Race analysis](#8-race-analysis)
9. [Championship](#9-championship)
10. [Track data](#10-track-data)
11. [Settings](#11-settings)
12. [Talking to Enzo](#12-talking-to-enzo)

---

## 1. Game settings

Enzo works from the UDP telemetry F1 25 sends. Two things to set in the game.

### Telemetry

Go to **Settings → Telemetry Settings**.

![Telemetry Settings in the settings menu](guide/game-telemetry-1.jpg)

Set the UDP TELEMETRY items like this:

| Item | Value |
|---|---|
| UDP Telemetry | **On** |
| UDP Broadcast Mode | Off |
| UDP IP Address | **127.0.0.1** (Enzo on the same PC) |
| UDP Port | **20777** |
| UDP Send Rate | **60 Hz** recommended |
| UDP Format | **2025** (2025 season) / **2026** (2026 Season Pack) |

![UDP format 2025](guide/game-telemetry-2025.jpg)

For the 2026 Season Pack, set **UDP Format to 2026**. Enzo still works on 2025, but the 2026 cars' new data (active aero, Overtake Mode) does not come through.

> The 2026 Season Pack should work in theory, but it is untested: I don't own the DLC. Please report anything odd in [Issues](../../issues).

![UDP format 2026](guide/game-telemetry-2026.jpg)

Your Telemetry and Show player names can be set either way.

### The radio button (UDP Action 1)

Pick a button to talk to Enzo. Go to **Settings → Controls, Vibration & Force Feedback**.

![Controls, Vibration & Force Feedback](guide/game-button-1.jpg)

Choose the control scheme you use (the one with the tick),

![The control scheme in use](guide/game-button-2.jpg)

and choose **Edit**.

![Edit](guide/game-button-3.jpg)

Near the end of the list, under **UDP CUSTOM ACTIONS**, assign a button to **UDP Action 1**. A wheel button or a keyboard key both work (the picture uses Alt).

![Assigning UDP Action 1](guide/game-button-4.jpg)

---

## 2. First start

1. Run `Enzo.exe`. A console window opens and the control room opens in your browser (http://127.0.0.1:8765).
2. On the first start the console asks for your **Gemini API key**. Make one at [Google AI Studio](https://aistudio.google.com/apikey), paste it and press Enter. The key is kept only on this PC, in `%LOCALAPPDATA%\Enzo\.env`.
   - **A free key is enough.** All you need is a Google account; no payment method. The developer uses a free key too. On the free tier, Google may use what is sent to improve its services.
   - **How to paste:** right-click **once** in the console window. Nothing shows when you paste - that is normal - so paste once and press Enter. Once saved, the console shows the key's first and last four characters.
   - How to make a key: [video guide](https://www.youtube.com/watch?v=JdKcFCLotZY) (Google Cloud)
   - To change the key, delete `%LOCALAPPDATA%\Enzo\.env` and start Enzo again: it asks once more.
3. The control room starts in English. To see it in Korean, set **UI language** at the top of the **Settings** tab to **한국어** and press **Save**.
4. Press ▶ at the top right of the control room and start a session in the game: Enzo comes on the radio.
   - **Start Enzo any time before the race.** Any moment before you press **Start Race** on the grid will do - the game's main menu, the career screen, the garage: press ▶ and Enzo connects when the session begins.

   ![Start Race on the grid](guide/game-start-race.jpg)

> To quit, press ✕ at the top right or close the console window.

---

## 3. The screen

Every tab has the same bar at the top.

- **Tabs:** Run, Race plan, Live timing, Strategy, Race analysis, Championship, Track data, Settings
- **Buttons on the right (from the left):**
  - 🎧 **Voice:** Enzo speaks his calls and answers. Off: they only appear as text.
  - ⏺ **Recording:** records the race, to replay or analyse later.
  - **Track recording:** a recording made to build a new track's corner map (see [Track data](#10-track-data)).
  - ▶ **Start / ■ Stop:** starts or stops receiving the game.
  - ✕ **Quit:** closes Enzo.
- **Status line:** track, session, lap, position and what is running (replaying, formation lap...).

---

## 4. Run

Where you start Enzo and replay recordings.

![Run tab](guide/run-replay-en.png)

- **Career:** the career this race belongs to; team names and colours follow it ([Championship](#9-championship)).
- **Live (game):** the game's telemetry settings. Hover over **Shortcuts** for the keys that work in the game:
  - `Ctrl+R` start with talk + recording
  - `Ctrl+P` start with talk only
  - `Ctrl+T` start a track recording
  - They work while the game's window is in front. To stop, press ■ in the control room.
- **Status:** mode, recording, replay file and position, packets received, and the log.
- **Replay a recording:** watch a recorded race again without the game.
  - Pick the speed (1x to max) and where to start (from the beginning / just before the first call / a time in seconds), then press ▶.
  - **Voice** plays Enzo's calls aloud (fixed at 1x).
  - **Typed questions** lets you type questions to Enzo in the Status box (needs voice).
  - ◀◀ ▶▶ (or the ← → keys) jump 10 seconds.

---

## 5. Race plan

Where you plan the race. A saved plan goes to Enzo at once, and he times the stops and tyres by it.

### Build strategy

![Build strategy](guide/plan-build-en.png)

- **Race details:** track, laps and grid position. While the game or a replay is running, **Load from game** fills them in. With no track, the plan is for the next race, wherever it is.
- **Draw your own strategy:** draw Plan A, B and C yourself.
  - Click a tyre to choose the compound; drag a pit lap to move it.
  - **+ Add stint** adds a stop; **Clear this plan** empties it.
  - The model estimate (against the quickest strategy) shows at the top right.
- **Leave it to Enzo:** enter a target position, an approach and a main rival, then **Ask Enzo to build the strategy**: he builds all three plans.
  - Plan A: the sound default / Plan B: the undercut / Plan C: the gamble
  - Tyre life and pit loss are worked out when left empty.
  - Notes for Enzo (English recommended) are kept in mind during the race.
- Changes count once you press **Save**. **Revert** goes back to the last save.

### Race strategies

![Race strategies](guide/plan-list-en.png)

- The three plans side by side. **Make starting plan** starts the race on that plan.
- **What Enzo receives:** the plans as Enzo is told them.
- **Earlier races at this track:** your past races here.

> During the race, say "Plan B" or "Plan A plus 2" (two laps later) on the radio, or change the plan on the [Strategy](#7-strategy) tab. After a live race the plan is cleared by itself.

---

## 6. Live timing

Everything about the race on one screen.

![Live timing](guide/dash-en.png)

- **Top:** weather with track and air temperature, number of cars, flashbacks used
- **Standings:** position, gap to the leader, interval, last and best lap, tyre and its age, stops, penalties; our car highlighted
- **Tyres:** wear and expected life of the set, and per wheel: wear, inner temperature verdict, surface and brake temperatures
- **Car:** fuel (in the tank, margin in laps, target per lap), ERS, brake bias, DRS, damage
- **Recent laps:** lap time, sectors, position, tyre, highest wear, fuel used, pit and safety-car marks
- **Radio:** Enzo's calls and your talks
- **Events:** overtakes, penalties, safety cars and other race events

---

## 7. Strategy

The strategy call right now, updated every second.

![Strategy](guide/strategy-en.png)

- **Race plan:** the plan in use and where you are on it. Pick Plan A/B/C and ±laps and press **Apply** to change it mid-race.
- **Box call:** whether to stop now and why, and where you would rejoin
- **Undercut:** whether we can undercut the car ahead, and whether the car behind can undercut us
- **Expected position once everyone has stopped:** the order after the cars ahead make their stops
- **Stop plan (tyre sets left):** laps remaining, life of the current tyres, life and pace of each set you have
- **Weather:** now and the forecast for the next 30 minutes, with rain chance
- **Cars ahead and behind, and pace:** gaps, pace per lap and tyres of the cars around us
- **Our lap times:** a lap time chart

---

## 8. Race analysis

A finished race or a recording, in detail.

![Race analysis](guide/analysis-en.png)

- **Source:** the race just run or a recording; then **Analyse**.
- **Apply to championship:** a race that reached the results screen can go into a career. Race or sprint is detected for you.
- **Summary:** result, grid, places gained, best lap, race pace, pit stops, penalties, warnings
- **Positions / lap times:** charts per driver; pick drivers in the legend.
- **Tyre stints:** every car's tyres and pit laps
- **Our laps:** time, sectors, position, tyre, wear and fuel per lap
- **Time lost by corner:** for each corner, how much quicker or slower you are than another car (seconds), how many metres earlier or later you brake, minimum and exit speed (yours / theirs), and why (late braking, early braking, corner speed, exit).
  - **Compare with:** the car with the best race pace at first; or another driver, your best corners (your quickest lap through each corner), or the track reference (the field's median in the race the corner map was made from).
  - The medians of the clean laps are compared (lap 2 on, without pit, safety car or invalid laps).
- **Final result, lock-ups and wheelspin by corner, our events, Enzo's radio and talk**

---

## 9. Championship

Driver and constructor standings of your careers; several careers can be kept apart.

![Championship](guide/champ-en.png)

- **Career saves:** enter a name and season and press **Create**; pick a career in the list.
- **Constructors:** worked out from the driver standings. Click a card to change a team's name or colour.
- **Driver standings:** names, teams, points, wins and podiums can be edited. **Fill with this race's drivers** brings in the current race's drivers. A surname alone is recognised.
- **Races applied:** the races applied from [Race analysis](#8-race-analysis); ↺ takes one back out.
- **Start new season:** keeps the standings as the past season and starts a new one.

> Ask Enzo "How's the championship?" and he answers for the career chosen on the [Run](#4-run) tab.

---

## 10. Track data

Corner maps per track. Enzo uses them to name corners ("lock-up into Turn 4").

![Track data](guide/tracks-en.png)

- **Tracks built:** maps of all 24 F1 25 tracks come with Enzo.
- **Map and corner table:** the map coloured by sector, and for each corner its direction, braking point, apex, angle and lowest speed
- **Build from a recording:** you can build a map for a track that has none.
  1. Switch on **Track recording** at the top right and press ▶ (or `Ctrl+T` in the game).
  2. Start a race on that track in the game. Recommended: AI difficulty 110, clear weather, collisions off, send rate 60 Hz.
  3. Once enough cars have run a clean lap, the recording ends by itself and the map is built at once. Pausing the game is fine.
  4. To build again from an older recording, choose it here and press **Build map**.

---

## 11. Settings

![Settings](guide/settings-en.png)

- **UI language:** the control room's language (English at first, or 한국어), apart from the language Enzo speaks.
- **Talk**
  - **Language:** the language Enzo speaks: English (default) with an Italian or a British accent, or Korean.
  - **Radio button mode:** Toggle (press to open, press again to send; closes by itself after 20 s) or Hold (talk while held)
  - **Number check on answers:** a wrong number in Enzo's answer is cut and corrected at once (quick), or answers are checked before they play (slower).
  - **Talk with Enzo:** off, the radio button does nothing and Enzo only makes his own calls.
- **Voice:** the voice, volume, team radio effect and speaking style (written in English). The flag buttons set English Enzo's and Korean Enzo's voices apart.
  - **Accent (English):** **Italian** or **British**. A button fills in that accent's style. With British, the first race records Enzo's fixed calls once more.
- **Radio pace:** quick settings (Quiet / Normal / Chatty) or the gaps in seconds. Urgent calls and pit/strategy calls always go out at once.
- **Calls to receive:** switch kinds of calls on or off: lap summary, position changes, DRS range, other drivers' news and more.
- **Save** applies from the next race. **Defaults** puts everything back.

---

## 12. Talking to Enzo

- In the game, press **UDP Action 1** to open the radio, talk, and press it again to send (toggle mode).
- Ask anything about the race, for example:
  - "How are the tyres?"
  - "What's the gap to Hamilton?"
  - "When should I box?"
  - "Plan B" / "Plan A plus 2" (change the plan)
  - "Tell me in five laps how the fuel is." (Enzo remembers and tells you)
  - "Where am I losing time?" (he answers with corners and brake points)
- Enzo waits for a straight before he talks, so he does not distract you in corners; urgent calls go out at once.
- **Corner coaching:** when you chase the car ahead, defend from the car behind, or a lap suddenly drops off, Enzo says on his own which corner costs time and whether you brake too early or too late. Only every few laps; switch it off under **Calls to receive** in the Settings tab.

---

Problems? Tell us in [Issues](../../issues). **Never post your API key.**
