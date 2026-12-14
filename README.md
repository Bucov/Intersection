**Intersection — by MAGI**

Watch the same intersection run with fixed traffic lights or AI-assisted control, then compare the results.

Intersection is a traffic simulation we made as Team MAGI for the Jigjoy October 2026 hackathon. We’re first-year students at the Faculty of Technical Sciences, University of Novi Sad.

<img width="1886" height="896" alt="image" src="https://github.com/user-attachments/assets/079ab674-5120-4322-9586-5e045a2ebc2c" />

The traditional controller just repeats a fixed schedule. The AI controller uses two agents that work at the same time and propose signal timings. When their proposals conflict, **JEV** (a TypeSafe decision model) decides which one to use through our [Mozaik JEV adapter fork](https://github.com/Bucov/mozaik-Jev-adapter). After that, a deterministic safety layer checks the change before the lights actually switch.

You can try the whole thing without any API keys or AI accounts. The default setup uses simulated responses. Connecting real Gemini, Claude and JEV models is optional, but we recommend trying it if you can.

## Run it on your computer

These instructions work from a fresh download or clone. You don’t need a code editor or any programming experience — you just copy the commands into a terminal.

### 1. Install the requirements

| Requirement | What to install |
| --- | --- |
| Node.js and npm | Install **Node.js 22 or newer** from [nodejs.org](https://nodejs.org/en/download). npm comes with it. |
| Git | Install from [git-scm.com](https://git-scm.com/downloads) if you want to clone. You can also just download the ZIP and skip Git. |
| Web browser | Any current browser with hardware acceleration/WebGL on for the 3D view. There’s a 2D fallback if 3D doesn’t work. |
| Internet | Needed to download the project and install dependencies. Live AI also needs it. The no-key demo doesn’t call any model providers. |

After installing Node.js (and Git if you want it), close and reopen your terminal. On Windows use Command Prompt; on macOS/Linux use Terminal.

Check that everything is working:

```sh
node --version
npm --version
```

Both should print a version. Node’s number needs to start with `v22` or higher. If a command isn’t recognised, restart the terminal and double-check the install.

### 2. Download the project

With Git:

```sh
git clone https://github.com/Bucov/Intersection.git
cd Intersection
```

If you already cloned it, just open a terminal inside the `Intersection` folder.

**Without Git:** go to the [GitHub repo](https://github.com/Bucov/Intersection), click **Code → Download ZIP**, extract it, open the folder, and open a terminal there. You should see `package.json`, `apps` and `packages`. On Windows you can type `cmd` in the File Explorer address bar inside that folder and press Enter.

All the commands below need to be run from this project folder.

### 3. Install and build

Run these one at a time and wait for each to finish:

```sh
npm ci
npm run build
```

`npm ci` downloads the dependencies. The build prepares the app. First install can take a few minutes. You only need to do this once (or again if dependencies change).

No separate database needed. The JEV adapter is already included in `vendor/`.

### 4. Start the simulation server

In the same terminal:

```sh
npm run dev:server
```

**Leave this terminal open.** It stays running — that’s normal. It usually listens on port `3001`.

On a fresh clone it uses mock AI, so no keys or `.env` file needed.

### 5. Start the website

Open a **second terminal** in the same project folder (keep the first one running) and run:

```sh
npm run dev:web
```

Leave this one open too. It will print a local address, usually:

**http://localhost:5173**

Open that exact address in your browser. If the port is already taken it might use a different one — just use whatever it prints.

### 6. Try your first run

1. Open **Settings** and set **Data source → Backend only**. It should say the backend is ready.
2. Click **intersection** in the header to go home.
3. Choose **Run traditional** for the fixed lights, or **Run AI** to try the AI controller (with mock responses).
4. Use **Pause**, the timeline and the info tabs to look around.
5. Click **compare** in the header to run both controllers on the same traffic.

If you just want a quick browser-only demo, go to **Settings → Data source → Offline demo**. That runs everything in the browser and doesn’t need the server terminal. The agents, arbitration and timings are all simulated in that mode.

### Stop or restart

Press **Ctrl+C** in each running terminal to stop. Closing the browser doesn’t stop the servers.

Next time just open two terminals in the project folder, run `npm run dev:server` in one and `npm run dev:web` in the other. No need to run `npm ci` again.

### Common setup problems

| Problem | What to do |
| --- | --- |
| `node`, `npm` or `git` not recognised | Install the missing one, then close and reopen the terminal. Git is optional if you use the ZIP. |
| npm can’t find `package.json` | You’re in the wrong folder. Open the terminal inside the project folder that has `package.json`. |
| PowerShell complains about `npm.ps1` | Use Windows Command Prompt instead. |
| Install fails | Make sure Node is 22+ and you have internet. Run `npm ci` again from the project folder. |
| Website says backend unavailable | Check that the first terminal is still running `npm run dev:server`. Default address is `http://127.0.0.1:3001`. |
| Website won’t open | Keep the web terminal running and use the exact URL it printed. |
| Animation is slow | **Settings → Rendering quality → Low**. |
| Session capacity reached | Restart the server terminal to clear the in-memory sessions. |

## Optional: connect real AI models

You can skip this and just use the default no-key demo. Live mode uses your own API keys and their quotas.

1. Copy `apps/server/.env.example` to a new file in the same folder called `.env` (not `.env.txt`). Open it in any plain-text editor.
2. In a terminal in the project folder, list the supported model names:

   ```sh
   npm run models -w @intersection/server
   ```

3. In the `.env` file, set these (replace the placeholders with real values from the list and your keys):

   ```dotenv
   DEMO_MODE=live
   JEV_MODE=live

   AGENT_A_PROVIDER=gemini
   AGENT_A_MODEL=PASTE_SUPPORTED_GEMINI_MODEL_NAME
   GEMINI_API_KEY=PASTE_YOUR_GEMINI_KEY

   AGENT_B_PROVIDER=claude
   AGENT_B_MODEL=PASTE_SUPPORTED_CLAUDE_MODEL_NAME
   ANTHROPIC_API_KEY=PASTE_YOUR_ANTHROPIC_KEY

   TYPESAFE_API_KEY=PASTE_YOUR_TYPESAFE_KEY
   MOZAIK_CLOUD=off
   ```

   Gemini keys come from [Google AI Studio](https://aistudio.google.com/), Claude from [Anthropic](https://console.anthropic.com/), and JEV from [TypeSafe’s console](https://console.typesafe.ai/). You can also run both agents on Gemini or both on Claude if you want — just set the matching provider and key. The normal direct Claude connection doesn’t need an `ANTHROPIC_BASE_URL` override.

4. Save the file and restart `npm run dev:server`. Set **Backend only** in Settings and start an AI run. Check the agent and JEV status — cars moving doesn’t always mean the live models are working, because there’s fallback control that can keep traffic going.

Your `.env` is ignored by Git. Keep the real keys only there. The browser-only demo stays simulated even if the server has live keys. To go back to no-key mode, set both `DEMO_MODE` and `JEV_MODE` to `mock` and restart the server.

<details>
<summary>Optional Mozaik cloud dashboard</summary>

You don’t need a Mozaik cloud account for the app to work. If you want to see the agent loops on their dashboard, run this once from the project folder:

```sh
npx @mozaik-ai/cloud-sdk pair
```

Follow the link it prints to sign in/approve, then set `MOZAIK_CLOUD=on` in `apps/server/.env` and restart the server. It streams agent-loop events. Set `MOZAIK_REDACTION=content` if you want to hide the prompt/answer content. Leave it off if you don’t care about the dashboard.

</details>

## Technical reference

We used React, TypeScript and Three.js (via React Three Fiber) for the frontend, Fastify + WebSockets for the server, Mozaik for the concurrent agents, and the JEV adapter for TypeSafe arbitration.

| Folder | What’s in it |
| --- | --- |
| `apps/web` | Website, 3D scenes and the browser-only demo |
| `apps/server` | Simulation server, safety rules and AI coordination |
| `packages/shared` | Shared types, schemas and decision counters |
| `vendor` | Packaged JEV adapter + source/verification info |
| `docs` | API docs, stats definitions, testing notes and benchmark stuff |

More details in [API contract](docs/API_CONTRACT.md), [Decision Stats](docs/DECISION_STATS.md), [testing](docs/TESTING.md), [traffic methodology and benchmarks](docs/TRAFFIC_CONTROL_TUNING.md), and [adapter provenance](vendor/README.md).

## Features

### Two ways to control the intersection

- **Traditional:** fixed schedule that doesn’t care about the actual traffic. No AI involved.
- **AI-assisted:** two agents watch North/South and East/West traffic at the same time and propose signal plans. JEV picks when they disagree. The safety layer checks the final request, and there’s a deterministic fallback if a decision fails.

Both use a simple four-way straight-through simulation. Mock mode on the backend tests the agent/adapter integration without real model calls. Live mode connects to the providers you set. There’s also a fully independent browser-only demo that doesn’t need the backend at all.

<img width="1732" height="803" alt="image" src="https://github.com/user-attachments/assets/f3f7c02b-3a98-4349-94ee-dee906e57f78" />

### Live 3D view and playback controls

You can watch cars, vans, buses/trucks and emergency vehicles approach, queue and go through the lights. Switch between angled and top camera, pause/resume, change speed, or reset. Space toggles play/pause when you’re not editing something. Low rendering quality and reduced-motion options are there for slower machines.

### Timeline and rewind

The timeline shows signal phases, agent requests, JEV arbitration and safety outcomes as rows of squares so you can see how decisions overlap and how long they take. There’s also a session strip with the signal history.

You can pause and scrub through recorded snapshots to look at earlier moments, then resume to go back to the live run. Rewind only shows recorded state — it doesn’t re-run old AI calls or permanently branch the simulation.

<img width="1283" height="322" alt="image" src="https://github.com/user-attachments/assets/9f80c5ff-4617-4ea4-b226-7fa090758b2e" />

### Scenarios and injected events

There are a few built-in scenarios: Normal Traffic, Rush Hour, Reverse Rush, Sudden Surge, Ambulance Priority and Competing Priorities. Some AI-specific ones show simultaneous proposals, uncertain arbitration or provider failure. A few outcomes are only guaranteed with the mock models — live responses can be different.

The Events menu also lets you throw in emergency vehicles, demand surges, temporary congestion or simulated provider faults while a run is going.

### Decision explanations and statistics

You can look at what the agents observed and proposed, what JEV selected, the rationale, confidence and safety outcomes. The event/transcript views help show why a plan was kept, changed, rejected or replaced by fallback.

<img width="1523" height="793" alt="image" src="https://github.com/user-attachments/assets/29a60cf0-fd47-46c3-8628-70661128c885" />

Stats separate proposals from accepted decisions and track agreement, JEV and fallback results. Traffic metrics include queues, completed trips, waiting/travel time, throughput and emergency signal delay. If something wasn’t measured it stays unavailable instead of showing as zero. Charts show how the run developed over time.

### Paired comparison

The **compare** page runs fixed-time and AI control in separate sessions with the same seed, scenario, traffic parameters and signal timings. You can watch both side by side, scrub through playback, and compare waiting, queues, completed trips, throughput and emergency delay.

Mock comparisons can run faster than real time. Live ones run at normal speed because the models take real time to respond. The results are just for that specific run — we don’t assume AI always wins.

### Settings and repeatable debugging

You can save a default scenario, duration, starting speed and an optional fixed seed. Expanding the config groups lets you change:

- Arrival rates and initial queues for each approach
- Initial green direction and min/fixed/max green times
- Yellow and all-red clearance
- Vehicle mix and police response probability
- Random surge/congestion chances and event intervals

Settings get validated before saving and apply to new runs. Traffic overrides are saved per scenario; custom signal timings apply to new runs across scenarios. You can also control data source, rendering quality and intro replay from here. Model selection, request timing and JEV confidence thresholds stay server-side.

To repeat the same traffic, paste the seed shown in the controls and use the same scenario, parameters and data source. **Use last run** restores the previous seed and config together. **Run again** and Reset keep the current seed. Leave Seed blank if you want fresh traffic.

### What this actually demonstrates (and doesn’t)

This is a simplified straight-lane hackathon simulation, not a real traffic control system and not proof that AI always improves traffic. A seed reproduces the generated inputs on the same engine/version and data source, but live model decisions, response times and manually injected events can still differ. Browser-demo timings are synthetic; backend inference timings are measured wall-clock time. Backend sessions live in memory and disappear when the server restarts. Browser settings are saved locally in that browser.
