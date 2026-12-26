<p align="center"><img src="logo/ares.svg" alt="A.R.E.S." width="460"></p>

# A.R.E.S. user guide

[한국어](GUIDE.md) · [README](README.md)

The race engineer of A.R.E.S. (AI Race Engineering Suite) is **Enzo**. Speaking English with the **British** accent he becomes **Frank**, and the control room turns to Frank's blue and his FRANK logo. This guide calls the engineer Enzo.

> **The more you race, the better it fits you.** A.R.E.S. measures your tyre wear, fuel use and pit loss in your own races, remembers them and uses them for the next race's strategy. On the same track and the same tyres, two drivers get different strategies. → [It learns from you](#it-learns-from-you)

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
11. [Talking to your engineer](#11-talking-to-your-engineer)

---

## 1. Game settings

A.R.E.S. works from the UDP telemetry F1 25 sends. Two things to set in the game, and one more we recommend.

### Telemetry

Go to **Settings → Telemetry Settings**.

![Telemetry Settings in the settings menu](guide/game-telemetry-1.jpg)

Set the UDP TELEMETRY items like this:

| Item | Value |
|---|---|
| UDP Telemetry | **On** |
| UDP Broadcast Mode | Off |
| UDP IP Address | **127.0.0.1** (A.R.E.S. on the same PC) |
| UDP Port | **20777** |
| UDP Send Rate | **60 Hz** recommended |
| UDP Format | **2025** (2025 season) / **2026** (2026 Season Pack) |

![UDP format 2025](guide/game-telemetry-2025.jpg)

For the 2026 Season Pack, set **UDP Format to 2026**. A.R.E.S. still works on 2025, but the 2026 cars' new data (active aero, Overtake Mode) does not come through.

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

1. Run `ARES.exe`. A console window opens and the control room opens in your browser (http://127.0.0.1:8765).
2. On the first start the console asks for your **Gemini API key**. Make one at [Google AI Studio](https://aistudio.google.com/apikey), paste it and press Enter. The key is kept only on this PC, in `%LOCALAPPDATA%\ARES\.env`.
   - **A free key is enough.** All you need is a Google account; no payment method. The developer uses a free key too. On the free tier, Google may use what is sent to improve its services.
   - **How to paste:** right-click **once** in the console window. Nothing shows when you paste - that is normal - so paste once and press Enter. Once saved, the console shows the key's first and last four characters.
   - How to make a key: [video guide](https://www.youtube.com/watch?v=JdKcFCLotZY) (Google Cloud)
   - To change the key, delete `%LOCALAPPDATA%\ARES\.env` and start A.R.E.S. again: it asks once more.
3. The control room starts in English. To see it in Korean, set **UI language** at the top of the **Settings** tab to **한국어** and press **Save**.
4. Press ▶ at the top right of the control room and start a session in the game: Enzo comes on the radio. Practice, qualifying and races all work.
   - **Start A.R.E.S. any time before the session.** For a race, any moment before you press **Start Race** on the grid will do - the game's main menu, the career screen, the garage: press ▶ and it connects when the session begins.

   ![Start Race on the grid](guide/game-start-race.jpg)

> To quit, press ✕ at the top right or close the console window.

---

## 3. The screen

Every screen has the same bar at the top.

- **Menus:** Home, Practice, Qualifying, Race, Career, Track data, Settings
  - Practice, Qualifying, Race and Career have sub-menus on the line below. A menu opens on its first sub-menu the first time, and on the one you last had open after that. Click the open menu again to go back to its first. Starting A.R.E.S. again starts afresh.
  - A **red dot** marks the menu of the session running in the game (or of the recording being replayed).
  - Click the **ENZO** logo (**FRANK** for Frank) at the top left to go Home.
- **Buttons on the right (from the left):**
  - 🎧 **Voice:** Enzo speaks his calls and answers. Off: they only appear as text.
  - ⏺ **Recording:** records the session, to replay or analyse later.
  - **Track recording:** a recording made to build a new track's corner map (see [Track data](#9-track-data)).
  - ▶ **Start / ■ Stop:** starts or stops receiving the game.
  - ✕ **Quit:** closes A.R.E.S.
- **Status line:** track, session, lap (time left in qualifying), position and what is running (replaying, formation lap...).

---

## 4. Home

Where you start the live session and replay recordings.

![Home](guide/home-en.png)

- **Career:** the career your live races go into. When a race ends and the results screen comes up, the result goes into that career by itself ([Career](#8-career)). Load a linked career in the game run with Swofty and it is chosen for you.
- **Live (game):** the game's telemetry settings. Hover over **Shortcuts** for the keys that work in the game:
  - `Ctrl+R` start with voice + recording
  - `Ctrl+P` start with voice (no recording)
  - `Ctrl+T` start a track recording
  - They work while the game's window is in front. To stop, press ■ in the control room.
- **Status:** mode, recording, replay file and position, packets received, and the log.
  - While replaying, drag the **knob** on the bar to play from any point.
  - Below the bar are its sections: the laps of a race, Q1, Q2 and Q3 of a qualifying, the runs of a practice. Click one to play from its start. Where space is short some names are hidden and only their marks show.
- **Replay a recording:** watch a recorded session again without the game.
  - Recordings are kept in a folder per session (**Practice / Qualifying / Race**, and track recordings). Click a folder's row to open it.
  - **Double-click** a file to play it at once, or click it and press ▶. While it plays, ▶ becomes pause (❚❚) with stop (■) right beside it. A jump made while paused stays paused at the new place. The 🗑 button sends a recording to the Recycle Bin.
  - Pick the speed (1x to max) and where to start (from the beginning / just before the first call / a time in seconds).
  - **Voice** plays Enzo's calls aloud (fixed at 1x).
  - **Typed questions** lets you type questions to Enzo in the Status box (needs voice).
  - ◀◀ ▶▶ (or the ← → keys) jump 10 seconds.

---

## 5. Practice

Sub-menus: **Live timing · Setup · Tyres & Fuel**

### Live timing

Live timing and Section analysis show only under the menu of the session you are in. Under the other menus there is a button that takes you to that session.

![Practice live timing](guide/practice-en.png)

- **Top:** time left, weather with track and air temperature, number of cars
- **Standings:** in best-lap order. Best lap, gap to the best, sectors (purple: overall best, green: personal best, yellow: the rest), last lap, laps, tyre, and status (garage, out lap, flying lap, in lap). Our car is highlighted.
- **Tyres, Car, Recent laps, Radio, Events:** as on the race's [live timing](#race-live-timing).
- In practice Enzo gives the lap time and the sector that cost time after each push lap, and when you come into the garage, the run's best lap and what the setup change did.

### Setup

![Setup](guide/setup-en.png)

- **3D car and setup items:** your current setup, on the same tabs as the game's setup screen (Aerodynamics, Transmission, Suspension Geometry, Suspension, Brakes, Tyres). Hover over an item to light up its part on the car; click it for an explanation. The **Explode** slider pulls the car apart.
- **Engineer:** pick what the car is doing (understeer, oversteer, lock-ups, wheelspin, bottoming out, slow on the straights, tyres overheating or not warming up), the part of the corner (entry, mid, exit), the corners (by speed, or by number on the map) and the **Change size**, then **Get a suggestion**: he tells you which items to change and to what. He checks the symptom in the telemetry first, and says so when the data does not match.
  - You can pick several problems, parts, speeds and corners together. Each problem the data shows gets its change, and changes that work against each other are avoided. After a run each problem has its own result and its own answer.
  - You can say it on the radio too, for example: "Rear's sliding on exit of the slow corners."
  - Enzo cannot change the game's setup himself. Enter the suggestion in the garage.
- **Setups this session:** each time the setup changes in the game it is kept as a new version. The table below compares the runs: setup version, tyre, push laps, best, balance (understeer or oversteer by part of the corner), lock-ups and wheelspin.

### Tyres & Fuel

![Tyres & Fuel](guide/practice-tyres-en.png)

- **Tyre sets:** the wear of every set you have (the mean of its four wheels), the life the game expects of it, the lap time against the set on the car (− is quicker) and the session the game suggests it for. Sets that are the same share a row; those you cannot use in this session are dimmed.
- **Measured life:** laps until the most worn wheel is at 70%, at the wear of your own laps on that compound in this session. It needs 3 laps on one set. Push laps wear tyres faster than a race does, so the race plan does not use it.
- **Fuel:** what is on board and how many laps it lasts, the use per lap (by the game and measured), and the race start fuel, once the race plan has the race's laps.

---

## 6. Qualifying

Sub-menus: **Live timing · Section analysis**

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
- **Section analysis:** as in the [race](#section-analysis), on each driver's PB. Laps recorded while the game fast-forwards count too, except those that cannot be timed well enough; a driver whose PB is left out has a * after the name: point at it for the reason. Another lap is compared instead if there is one.

---

## 7. Race

Sub-menus: **Live timing · Race plan · Strategy · Section analysis · Race analysis**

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
- **Start fuel:** once the laps are filled in, it says how much fuel to start with, in spare laps as the game shows them. Set it in the game before you press **Start Race**. It gets more accurate with the fuel use of every race you finish.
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

> **When you drive past the pit lap:** he calls it once more on the next lap. If you still stay out, he suggests a new lap on the one after that: "yes" changes the plan, "no" leaves you out. No call when no stop is needed any more.

> **Under a red flag:** he says which tyres to restart on, from the laps to go, the life and pace of the sets you have, the two-compound rule and the weather. Ask about the others ("what about softs?"). Restart on another set and the stops left in the plan are made again for it by themselves, and he tells you.

> **In the rain:** rain alone brings no call. He calls you in for inters or wets once the track is wet enough. The surest sign is DRS: when it goes off, it is time for inters; when it is back, for slicks. The other cars' tyres and lap times count too. With too few laps left to win the stop back, he tells you to stay out. After a wet start, or a change of tyres for the rain, the plan is made again by itself.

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

### It learns from you

**Enzo's strategy is made for you, not for an average driver.** It starts from default figures, and every race moves them towards what was measured in your own driving. There is nothing to switch on or type in.

| What it learns | What changes |
|---|---|
| **Your tyre wear** (by track and compound) | Stops and tyres go by how long a set really lasts with you, not by the life the game expects. If you look after your tyres you get longer stints; if you use them hard, earlier stops. |
| **Your fuel use** | The start fuel in the race plan |
| **The pit loss at each track** | How many stops and when, where you rejoin, the undercut |
| **How much your laps vary** | Telling the real effect of a setup change from your usual variation |
| **The time you lose with a damaged wing** | Whether to come in for a new wing |
| **Your out-lap time** | Whether there is time for another run in qualifying |

- **It counts from your first race.** The latest races count most, so the figures follow you as your driving changes.
- **Each track is learned on its own.** At a new track it starts from your figures at the others. Tyre wear is kept apart for the 2025 and 2026 cars.
- **It adapts during the race, too.** Once enough wear and pace is measured in this race, that comes first.
- It learns only from live sessions with A.R.E.S. running, not from replays, and tyre wear only from races.
- What it has learned is kept on this PC in `%LOCALAPPDATA%\ARES\races\tracks.json` and stays when you update A.R.E.S.

### Section analysis

![Section analysis](guide/sections-en.png)

How long each driver takes through the slow, medium and fast corners and down the straights. The quickest driver in each is shown with the time in purple, the others with the gap to that driver (+ seconds).

- Click a column's title for the order in that part.
- In a race it is the middle of the last 5 clean laps, shown once each driver has 2. Laps far off the pace after a crash or a spin are left out.
- Corners taken flat out count as straights.
- Click a driver and **Analysis** shows what differs from the quickest driver in each part. Corners: the time lost on entry, in the middle and on exit, the braking point and the speeds. Straights: tow & DRS, corner exit, battery and the car itself. Green is quicker, red slower.
- **Analyse:** the driver clicked in the table; the button changes it too.
- **Compare with:** the quickest driver in each part at first. The button lets you pick any one driver instead.
- The map below shows only the corners or straights of that kind: green where the driver is quicker than the one compared with, red where slower, white where the difference is within the error. Point at the track or a number for the difference.
- **Team** compares the cars instead of the drivers. Each team is its two AI cars together; our car goes by our team-mate's laps. Grey in the table is within the error.
  - In a race each corner goes by the laps a car got through it well, so laps stuck behind another car are left out. The straights go by the car's own speed, without tow and DRS.
  - **Compare with** is the quickest team in each part at first; the button lets you pick any team. The number under the team's name is the difference to it.
  - The driver picked in the table goes on as that driver's team when you change to **Team**.
- You can also ask: "How are we in the slow corners?", "Is Ferrari quick in the fast corners?", "Why are we slow in the slow corners?", "Is it the car or me?", "How does our car compare with the McLaren?"

### Race analysis

A finished race or a recording, in detail.

![Race analysis](guide/analysis-en.png)

- **Source:** the race just run or a recording; then **Analyse**.
- **Summary:** result, grid, places gained, best lap, race pace, pit stops, penalties, warnings
- **Positions / lap times:** charts per driver; pick drivers in the legend.
- **Tyre stints:** every car's tyres and pit laps
- **Our laps:** time, sectors, position, tyre, wear and fuel per lap
- **Section analysis:** the same comparison as the [Section analysis](#section-analysis) tab, over the whole race instead of the last laps. You pick whom to compare with in the same way.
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

- Each card is a career: its name, the date of the last race, our team (a colour dot or its [logo](#team-logos), and its name), our driver, the last race (track and our position), and the season with our championship position and points.
  - A **My Team** career shows the team name only, and the team's position.
- The career raced most recently comes first.
- Pick a card with the arrows, the ← → keys or a click. Click the picked card again, press Enter or **Open career** to open it.
- **+ New career**: type a name and pick the game career it follows. Nothing to pick? See [Linking a career with Swofty](#linking-a-career-with-swofty) first.
- Race results, standings, the entry list and the season follow the game by themselves.
- Under the cards: **Rename** and **Delete**.

### Linking a career with Swofty

A career in A.R.E.S. follows one in the game, so **Swofty is required.** The A.R.E.S. add-on for Swofty reads the game's careers. It only reads: your saves are not changed. Everything else (radio, strategy, practice, qualifying) works without Swofty.

**Installing the add-on (once)**

1. Install the [Swofty Launcher](https://launcher.swofty.net/guide/installation). It is free.
2. Drag the file `ares.career-reader.swoftyaddon` from the A.R.E.S. folder onto the Swofty Launcher window. Do not unzip it.
3. Turn on **A.R.E.S. Career Reader** on Swofty's **Addons** page. It is off right after you install it. An add-on is turned on for each profile separately.
4. Start the game with Swofty's **Play**. The first start can take a few minutes to prepare.

- What the add-on reads is kept only on this PC, in `%LOCALAPPDATA%\Swofty\addon-storage\ares.career-reader`.
- A game started with Swofty is for offline single player only. To play online, start it from Steam or the EA app as usual.
- Tested with the EA app version only. If something is wrong with the Steam version, please tell us in [Issues](../../issues).
- With a new version of A.R.E.S., drag the add-on file of the new folder in again.

**Loading your careers**

**Only careers you have run once with Swofty are listed.** Do this once for each career:

1. In Swofty, start F1 25 with the profile that has the A.R.E.S. add-on on.
2. Load the career in the game and go as far as the team headquarters. You do not have to race.
3. In the Career menu of A.R.E.S., press **+ New career**: the career is in the list.

![New career](guide/career-new-en.png)

- With several careers, load each of them once to see them all.
- Keep playing a linked career through Swofty. A Swofty profile can keep its own saves, so what you do without Swofty may not carry over to the linked career.
- The figures are updated while you are in the team headquarters, not during a race.

### Results

An open career has sub-menus: **season · Races · Drivers · Teams · Car Performance · R&D · Entry List**

![Race result](guide/career-race-en.png)

- **Races:** the season's grands prix. Pick one for position, number, driver, team, laps, time or retirement, and points. With a sprint, switch between the race result and the sprint result.
- **Drivers / Teams:** the championship standings. Pick a driver or a team for their results and points race by race.
- Click a grand prix, driver or team name in a table to go to it. The ‹ › buttons above the title go back and forward.
- Drivers show with their full names on the career pages (surnames only elsewhere and on the radio).

![Drivers' standings](guide/career-drivers-en.png)

- Races driven with A.R.E.S. running show laps and times too; the others have the game's positions and points only.
- **R&D:** every team's car ratings, the upgrades you can start now and those in progress.

![R&D](guide/career-rnd-en.png)

### Entry list

![Entry list](guide/career-entry-en.png)

- Each team is a card in its colour with its two drivers. Click a card to change the team's name, colour or logo.

### Team logos

A.R.E.S. comes without team logos: at first the standings and the career cards show a dot in the team's colour. You can add a logo of your own for each team.

![Changing a team's name, colour and logo](guide/career-team-en.png)

1. On the entry list, click the team's card.
2. Under **Logo**, press **Choose file** and pick an SVG, PNG, JPG or WebP file. One with a transparent background works best.
3. The previews show it on the entry list, in the standings and on the career list. If needed, set **Logo on the team colour** to its own colours, white or black.
4. Press **Save**.

- The logo is for that season of that career only.
- **Remove logo**, then **Save**, takes off just the logo; **Default** resets the name, colour and logo.
- To add many teams' logos to every career at once, use a [logo and font pack](#logo-and-font-pack). A logo you picked yourself goes before the pack's.

### How results get in

- **From the game:** results and standings follow the linked game career by themselves. A race driven with A.R.E.S. closed comes in the next time you are in the team headquarters, as long as the game was run with Swofty.
- **From the race you drive:** choose a career on [Home](#4-home) and race live: when the race ends and the results screen comes up, the result goes into that career. Race or sprint is told apart for you, and the points are the game's. Replays do not go in.
- **From a recording:** **+ Add from a recording** on the Races page adds a race recording.

### Car performance

![Car performance](guide/career-cars-en.png)

How quick each team's car is, from all the races of the season: the gap to the quickest team in percent, over the lap, in the slow, medium and fast corners and on the straights.

- Click a column to sort by it, and a team for its races one by one.
- The latest races count most. Grey is a difference within the error. One race alone says little; the more races, the surer it gets.
- **Change:** shown when a car has clearly become quicker or slower in the latest races.
- It is kept by itself when you race to the end and the results screen comes up, and when you add a result from a recording. Races with the game's equal **car performance** are left out.
- Our team goes by our team-mate's laps, so your own driving is not in it.
- You can also ask: "Where is our car weak this season?", "Has Ferrari's car got better?", "Who will be strong at Spa?"

> Ask Enzo "How's the championship?" and he answers for the career chosen on Home.

---

## 9. Track data

Corner maps per track. Enzo uses them to name corners ("lock-up into Turn 4").

![Track data](guide/tracks-en.png)

- **Tracks built:** maps of all 24 F1 25 tracks come with A.R.E.S.
- **Map and corner table:** the map coloured by sector, and for each corner its direction, braking point, apex, angle and lowest speed
- **Build from a recording:** you can build a map for a track that has none.
  1. Switch on **Track recording** at the top right and press ▶ (or `Ctrl+T` in the game).
  2. Start a race on that track in the game. Recommended: AI difficulty 110, clear weather, collisions off, send rate 60 Hz.
  3. Once enough cars have run a clean lap, the recording ends by itself and the map is built at once. Pausing the game is fine.
  4. To build again from an older recording, choose it here and press **Build map**.

---

## 10. Settings

![Settings](guide/settings-en.png)

- **UI language:** the control room's language (English at first, or 한국어), apart from the language your engineer speaks.
- **Talk**
  - **Language:** the language your engineer speaks: English (default) with Enzo's Italian or Frank's British accent, or Korean (Enzo).
  - **Radio button mode:** Toggle (press to open, press again to send; closes by itself after 20 s) or Hold (talk while held)
  - **Number check on answers:** a wrong number in Enzo's answer is cut and corrected at once (quick), or answers are checked before they play (slower).
  - **Talk with Enzo:** off, the radio button does nothing and Enzo only makes his own calls.
- **Voice:** the voice, volume, team radio effect and speaking style (written in English). The flag buttons set English Enzo's and Korean Enzo's voices apart.
  - **Accent (English):** **Italian · Enzo** or **British · Frank**. A button fills in that accent's style. Save with British and your engineer is Frank, with his colour and logo. The first race records Frank's fixed calls once.
- **Logo and font pack:** adds team logos and fonts from one zip file (see [below](#logo-and-font-pack)).
- **Radio pace:** quick settings (Quiet / Normal / Chatty) or the gaps in seconds. Urgent calls and pit/strategy calls always go out at once.
- **Calls to receive:** grouped by session. A row's switch turns all of that session's calls on or off; click the row to open it and switch each kind of call.
  - **Race:** summary every lap, positions gained, DRS / Overtake range, news of other drivers, fastest lap, tyre comparison with the cars ahead and behind, short debrief after the flag
  - **Qualifying:** after-lap report, drop zone, last-run alert, out lap, flying-lap car closing
  - **Practice:** push lap times, run reports
  - **All sessions:** tyre and brake temperatures and battery, questions Enzo asks first, technical advice, corner coaching
- **Problem report:** **Make report file (zip)** makes a zip file with the error log, the version and the settings. No API key, recordings, careers or conversations go into it. Please attach it when you report a problem.
- **Save** applies from the next session. **Defaults** puts everything back.

### Logo and font pack

Adds a zip file with team logos, fonts or both to A.R.E.S.

1. Leave the zip file as it is; do not unzip it.
2. Press **Choose pack (zip)** and pick the file. It applies at once, without **Save**.
3. **Remove logo** and **Remove fonts** take each part off again.

A new pack only replaces what it holds: one with just fonts leaves your logos alone. Packs are kept in `%LOCALAPPDATA%\ARES`, so they stay when you update A.R.E.S.

**Making your own**

```
my-pack.zip
├─ 2025/
│  ├─ ferrari.svg
│  ├─ ferrari-white.svg
│  └─ …
├─ 2026/
│  └─ …
├─ MyFont-Regular.otf
├─ MyFont-Bold.otf
└─ MyFont-Wide.otf
```

- **Logos:** in a season's folder (`2025`, `2026`), two SVG files per team: `<team>.svg` in colour and `<team>-white.svg` in white. A team needs both.
  - Team names: `alpine`, `astonmartin`, `ferrari`, `haasf1team`, `mclaren`, `mercedes`, `racingbulls`, `redbullracing`, `williams`, `kicksauber` (2025), `audi` (2026), `cadillac` (2026)
  - A team with a logo for one season only uses it in the other season too.
- **Fonts:** OTF, TTF, WOFF or WOFF2 files with `Regular` (text), `Bold` (bold text) or `Wide` (headings and large numbers) in their names. Any folder will do; italics are not used.
- Up to 60 MB for the zip and 25 MB for each font.

> Logos and fonts belong to their owners. Check a file's terms before you use or share it.

---

## 11. Talking to your engineer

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
