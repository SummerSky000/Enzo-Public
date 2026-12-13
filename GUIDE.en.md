# Enzo user guide

[한국어](GUIDE.md) · [README](README.md)

1. [Game settings](#1-game-settings)
2. [First start](#2-first-start)
3. [The screen](#3-the-screen)
4. [Home](#4-home)
5. [Practice](#5-practice)
6. [Qualifying](#6-qualifying)
7. [Race](#7-race)
8. [Career](#8-career)
9. [Track data](#9-track-data)
10. [Settings](#10-settings)
11. [Talking to Enzo](#11-talking-to-enzo)

---

## 1. Game settings

Enzo works from the UDP telemetry F1 25 sends. Two things to set in the game, and one more we recommend.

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

### Mute the game's engineer (recommended)

The game has its own race engineer, who would talk over Enzo. Go to **Settings → Audio Settings**.

![Audio Settings in the settings menu](guide/game-audio-1.jpg)

Under **MIX**, turn **Speech** down to **0**. Only the voices in the game go quiet; the cars and the music stay.

![Speech at 0](guide/game-audio-2.jpg)

---

## 2. First start

1. Run `Enzo.exe`. A console window opens and the control room opens in your browser (http://127.0.0.1:8765).
2. On the first start the console asks for your **Gemini API key**. Make one at [Google AI Studio](https://aistudio.google.com/apikey), paste it and press Enter. The key is kept only on this PC, in `%LOCALAPPDATA%\Enzo\.env`.
   - **A free key is enough.** All you need is a Google account; no payment method. The developer uses a free key too. On the free tier, Google may use what is sent to improve its services.
   - **How to paste:** right-click **once** in the console window. Nothing shows when you paste - that is normal - so paste once and press Enter. Once saved, the console shows the key's first and last four characters.
   - How to make a key: [video guide](https://www.youtube.com/watch?v=JdKcFCLotZY) (Google Cloud)
   - To change the key, delete `%LOCALAPPDATA%\Enzo\.env` and start Enzo again: it asks once more.
3. The control room starts in English. To see it in Korean, set **UI language** at the top of the **Settings** tab to **한국어** and press **Save**.
4. Press ▶ at the top right of the control room and start a session in the game: Enzo comes on the radio. Practice, qualifying and races all work.
   - **Start Enzo any time before the session.** For a race, any moment before you press **Start Race** on the grid will do - the game's main menu, the career screen, the garage: press ▶ and Enzo connects when the session begins.

   ![Start Race on the grid](guide/game-start-race.jpg)

> To quit, press ✕ at the top right or close the console window.

---

## 3. The screen

Every screen has the same bar at the top.

- **Menus:** Home, Practice, Qualifying, Race, Career, Track data, Settings
  - Practice, Qualifying, Race and Career have sub-menus on the line below. A menu always opens on its first sub-menu.
  - A **red dot** marks the menu of the session running in the game (or of the recording being replayed).
  - Click the **ENZO** logo at the top left to go Home.
- **Buttons on the right (from the left):**
  - 🎧 **Voice:** Enzo speaks his calls and answers. Off: they only appear as text.
  - ⏺ **Recording:** records the session, to replay or analyse later.
  - **Track recording:** a recording made to build a new track's corner map (see [Track data](#9-track-data)).
  - ▶ **Start / ■ Stop:** starts or stops receiving the game.
  - ✕ **Quit:** closes Enzo.
- **Status line:** track, session, lap (time left in qualifying), position and what is running (replaying, formation lap...).

---

## 4. Home

Where you start Enzo and replay recordings.

![Home](guide/home-en.png)

- **Career:** the career your live races go into. When a race ends and the results screen comes up, the result goes into that career by itself ([Career](#8-career)).
- **Live (game):** the game's telemetry settings. Hover over **Shortcuts** for the keys that work in the game:
  - `Ctrl+R` start with voice + recording
  - `Ctrl+P` start with voice (no recording)
  - `Ctrl+T` start a track recording
  - They work while the game's window is in front. To stop, press ■ in the control room.
- **Status:** mode, recording, replay file and position, packets received, and the log.
  - While replaying, drag the **knob** on the bar to play from any point.
- **Replay a recording:** watch a recorded session again without the game.
  - Recordings are kept in a folder per session (**Practice / Qualifying / Race**, and track recordings). Click a folder's row to open it.
  - **Double-click** a file to play it at once, or click it and press ▶. The 🗑 button sends a recording to the Recycle Bin.
  - Pick the speed (1x to max) and where to start (from the beginning / just before the first call / a time in seconds).
  - **Voice** plays Enzo's calls aloud (fixed at 1x).
  - **Typed questions** lets you type questions to Enzo in the Status box (needs voice).
  - ◀◀ ▶▶ (or the ← → keys) jump 10 seconds.

---

## 5. Practice

Sub-menus: **Live timing · Setup**

### Live timing

![Practice live timing](guide/practice-en.png)

- **Top:** time left, weather with track and air temperature, number of cars
- **Standings:** in best-lap order. Best lap, gap to the best, sectors (purple: overall best, green: personal best, yellow: the rest), last lap, laps, tyre, and status (garage, out lap, flying lap, in lap). Our car is highlighted.
- **Tyres, Car, Recent laps, Radio, Events:** as on the race's [live timing](#race-live-timing).
- In practice Enzo gives the lap time and the sector that cost time after each push lap, and when you come into the garage, the run's best lap and what the setup change did.

### Setup

![Setup](guide/setup-en.png)

- **3D car and setup items:** your current setup, on the same tabs as the game's setup screen (Aerodynamics, Transmission, Suspension Geometry, Suspension, Brakes, Tyres). Hover over an item to light up its part on the car; click it for an explanation. The **Explode** slider pulls the car apart.
- **Engineer:** pick what the car is doing (understeer, oversteer, lock-ups, wheelspin, bottoming out, slow on the straights, tyres overheating or not warming up), the part of the corner (entry, mid, exit), the speed and the **Change size**, then **Get a suggestion**: he tells you which items to change and to what. He checks the symptom in the telemetry first, and says so when the data does not match.
  - You can say it on the radio too, for example: "Rear's sliding on exit of the slow corners."
  - Enzo cannot change the game's setup himself. Enter the suggestion in the garage.
- **Setups this session:** each time the setup changes in the game it is kept as a new version. The table below compares the runs: setup version, tyre, push laps, best, balance (understeer or oversteer by part of the corner), lock-ups and wheelspin.

---

## 6. Qualifying

Sub-menu: **Live timing**

![Qualifying live timing](guide/quali-en.png)

- **Standings:** in best-lap order, as in practice. The **red line** is the cut-off; the cars below it, in the drop zone, are dimmed.
- **Qualifying card:** the segment (Q1, Q2, Q3) and time left, our position, the cut-off, our ideal lap (best sectors added up), new softs left, whether there is time for another run and when to leave by, and this session's out-lap time.
- **Enzo's calls:**
  - after each lap: position, gap to pole, margin to the cut-off
  - when another car's lap puts us into the drop zone or out of it
  - at once when a lap is deleted ("Lap deleted")
  - in the garage, 30 seconds before the last moment to go out
  - once on the out lap: tight time, a car close ahead, cold tyres, battery
  - when a car on a flying lap is closing and you should let it by
  - next to nothing during a push lap.
- After qualifying, your grid position goes into the [race plan](#race-plan) by itself.

---

## 7. Race

Sub-menus: **Live timing · Race plan · Strategy · Race analysis**

### Race live timing

Everything about the race on one screen.

![Race live timing](guide/race-en.png)

- **Top:** weather with track and air temperature, number of cars, the game's pit window, flashbacks used
- **Standings:** position, gap to the leader, interval, last and best lap, tyre and its age, stops, penalties; our car highlighted
- **Tyres:** wear and expected life of the set, and per wheel: wear, inner temperature verdict, surface and brake temperatures
- **Car:** fuel (in the tank, margin in laps, target per lap), ERS, brake bias, DRS (or the 2026 active aero), damage
- **Recent laps:** lap time, sectors, position, tyre, highest wear, fuel used, pit and safety-car marks
- **Radio:** Enzo's calls and your talks
- **Events:** overtakes, collisions, penalties, safety cars and other race events

### Race plan

Where you plan the race. A saved plan goes to Enzo at once, and he times the stops and tyres by it.

![Build strategy](guide/plan-build-en.png)

- **Race details:** track, laps and grid position. While the game or a replay is running, **Load from game** fills them in. If you ran qualifying with Enzo, the grid is already there. With no track, the plan is for the next race, wherever it is.
- **Draw your own strategy:** draw Plan A, B and C yourself.
  - Click a tyre to choose the compound; drag a pit lap to move it.
  - **+ Add stint** adds a stop; **Clear this plan** empties it.
  - The model estimate (against the quickest strategy) shows at the top right.
- **Leave it to Enzo:** enter a target position, an approach and a main rival, then **Ask Enzo to build the strategy**: he builds all three plans.
  - Plan A: the sound default / Plan B: the undercut / Plan C: the gamble
  - Tyre life and pit loss are worked out when left empty.
  - Notes for Enzo (English recommended) are kept in mind during the race.
- Changes count once you press **Save**. **Revert** goes back to the last save.

![Race strategies](guide/plan-list-en.png)

- **Race strategies:** the three plans side by side. **Make starting plan** starts the race on that plan.
- **What Enzo receives:** the plans as Enzo is told them.
- **Earlier races at this track:** your past races here.

> During the race, say "Plan B" or "Plan A plus 2" (two laps later) on the radio, or change the plan on the [Strategy](#strategy) screen. After a live race the plan is cleared by itself.

### Strategy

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

### Race analysis

A finished race or a recording, in detail.

![Race analysis](guide/analysis-en.png)

- **Source:** the race just run or a recording; then **Analyse**.
- **Summary:** result, grid, places gained, best lap, race pace, pit stops, penalties, warnings
- **Positions / lap times:** charts per driver; pick drivers in the legend.
- **Tyre stints:** every car's tyres and pit laps
- **Our laps:** time, sectors, position, tyre, wear and fuel per lap
- **Time lost by corner:** for each corner, how much quicker or slower you are than another car (seconds), how many metres earlier or later you brake, minimum and exit speed (yours / theirs), and why (late braking, early braking, corner speed, exit).
  - **Compare with:** the car with the best race pace at first; or another driver, your best corners (your quickest lap through each corner), or the track reference (the field's median in the race the corner map was made from).
  - The medians of the clean laps are compared (lap 2 on, without pit, safety car or invalid laps).
- **Final result, lock-ups and wheelspin by corner, our events, Enzo's radio and talk**

---

## 8. Career

Race results and driver and team standings, per career. The pages follow the layout of the official F1 results pages.

### Careers

The Career menu always opens on the list of careers.

![Careers](guide/career-list-en.png)

- Each card is a career: its name, the date of the last race, our team (a colour dot and its name), our driver, the last race (track and our position), and the season with our championship position and points.
  - A **My Team** career shows the team name only, and the team's position.
- Pick a card with the arrows, the ← → keys or a click. Click the picked card again, press Enter or **Open career** to open it.
- **+ New career** makes one; under the cards, **Rename**, **Start new season** (keeps the standings as the past season) and **Delete**.

### Results

An open career has sub-menus: **season · Races · Drivers · Teams · Entry List**

![Race result](guide/career-race-en.png)

- **Races:** the season's grands prix. Pick one for position, number, driver, team, laps, time or retirement, and points. With a sprint, switch between the race result and the sprint result.
- **Drivers / Teams:** the championship standings. Pick a driver or a team for their results and points race by race.
- Click a grand prix, driver or team name in a table to go to it. The ‹ › buttons above the title go back and forward.
- Drivers show with their full names on the career pages (surnames only elsewhere and on the radio).

![Drivers' standings](guide/career-drivers-en.png)

- **Edit:** at the top right of this season's race result, drivers' standings and teams' standings, points can be corrected by hand. A race's points change the driver's total as well.
- **Take this result out:** removes this season's race result from the career.

### Entry list

![Entry list](guide/career-entry-en.png)

- Each team is a card in its colour with its two drivers. Click a card to change the team's name or colour; click a driver's name to edit it in place (empty: removed).
- **Fill with this race's drivers** brings in the drivers of the race running now.

### How results get in

- **By themselves:** choose a career on [Home](#4-home) and race live: when the race ends and the results screen comes up, the result goes into that career. Race or sprint is told apart for you, and the points are the game's. Replays do not go in.
- **From a recording:** **+ Add from a recording** on the Races page adds a race recording.

> Ask Enzo "How's the championship?" and he answers for the career chosen on Home.

---

## 9. Track data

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

## 10. Settings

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
- **Calls to receive:** grouped by session. A row's switch turns all of that session's calls on or off; click the row to open it and switch each kind of call.
  - **Race:** summary every lap, positions gained, DRS / Overtake range, news of other drivers, fastest lap, tyre comparison with the cars ahead and behind, short debrief after the flag
  - **Qualifying:** after-lap report, drop zone, last-run alert, out lap, flying-lap car closing
  - **Practice:** push lap times, run reports
  - **All sessions:** tyre and brake temperatures and battery, questions Enzo asks first, technical advice, corner coaching
- **Save** applies from the next session. **Defaults** puts everything back.

---

## 11. Talking to Enzo

- In the game, press **UDP Action 1** to open the radio, talk, and press it again to send (toggle mode).
- Ask anything about the session, for example:
  - Race
    - "How are the tyres?"
    - "What's the gap to Hamilton?"
    - "When should I box?"
    - "Plan B" / "Plan A plus 2" (change the plan)
    - "Tell me in five laps how the fuel is." (Enzo remembers and tells you)
  - Qualifying
    - "How far off the cut-off am I?"
    - "Do I have time for another run?"
  - Practice
    - "The car's understeering in the slow corners."
    - "What did the last setup change do?"
    - When Enzo asks after a run on a setup change: "That fixed it." or "Better, but not there yet." (he gives the next change)
  - Any session
    - "Where am I losing time?" (he answers with corners and brake points)
- Enzo waits for a straight before he talks, so he does not distract you in corners; urgent calls go out at once.
- **Corner coaching:** when you chase the car ahead, defend from the car behind, or a lap suddenly drops off, Enzo says on his own which corner costs time and whether you brake too early or too late. Only every few laps; switch it off under **Calls to receive** in Settings.

---

Problems? Tell us in [Issues](../../issues). **Never post your API key.**
