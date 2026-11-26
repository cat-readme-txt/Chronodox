# How Chronodox works

Chronodox builds three maps for each match and applies one set of rules across them. The browser draws the boards, tracks what each player can see, and resolves actions. A small Node.js server connects the browsers for queue and room matches. The same game rules and computer opponent also power AI self-play.

[Player guide](player-guide.md) · [AI and self-play](ai-training.md) · [Back to the README](../README.md)

## From a click to a turn

1. A timeline canvas, action button, or terminal command identifies the acting agent and submits an action.
2. The game store checks the turn, selection, and action budget. The rules engine resolves the action immediately, pays any intel cost, and updates the board, agent locations, and reports.
3. The game redraws each board from the local player's view of enemy positions. At the handoff, it also checks timeline occupation and contact-based reveals.
4. After both players act, the game clears temporary effects, collects rewards, adds intel income, rolls for a new reward, and refreshes action budgets. The AI uses the same action resolver as the player's moves.

React renders the screens. Zustand stores the active game and interface state, TypeScript defines the shared game data, and HTML Canvas draws the maps and battle effects. Framer Motion handles transitions, Tailwind handles styling, and Vite builds the browser app and the two Node.js tools.

## How the maps are made

A match starts with a randomly generated map for each of the Past, Present, and Future. Each map gets its own cities, routes, and name list. The generator lays out one to three nodes shared by all three periods and can add up to three nodes shared by pairs of periods. Each linked city has its own name and control state, and the members of a node share the same relative board position and node ID.

The generator samples locations with extra separation around crowded points and adds routes in two passes. It first connects the cities in left-to-right order to give each board a connected starting network. It then scores nearby pairs using distance, crowding around cities, and a preference for connections to traversal nodes. It measures crowding at the route endpoints and along the planned route. This second pass avoids tight route angles, and each city has at most four routes. A paradox can later break the network. [Map generator](../src/engine/mapGenerator.ts).

## What the game tracks

| State | How it is used |
| --- | --- |
| City and route map | Records city ownership, intact routes, shared node membership, and destroyed locations. Routes stay inside one timeline. A shared node is a separate link between its cities. |
| Agent origin and location | An agent keeps its origin through every jump. Current timeline and city determine movement and which intel pool pays for actions. The win and paradox checks use origin. |
| Cover and vision | Each player has a set of revealed enemy agents and a set of possible cities for hidden agents. The canvas uses those estimates and the last known city to draw enemy markers. |
| Round state | Stores actions remaining per agent, intel per player and timeline, temporary effects, held timelines, rewards, turn deadlines, and the outcome. |
| Interface state | Tracks selections, the feed, the traversal picker, audio cues, tutorial prompts, and the active terminal transcript. |

The guided tutorial uses the same canvas and actions with staged resources and scripted lessons. Its enemy travel demonstration finds a shortest route to a suitable node. The undo history is kept for the active turn. A suspended solo match is serialized to the tab's session storage, while the AI recording archive uses browser local storage. [Game types](../src/types/game.ts) and [game store](../src/store/gameStore.ts).

## How the computer picks actions

The engine builds candidates for agents with actions left. It scores options such as taking an enemy city, attacking at the current city, taking a route toward a reward, and traveling to a valuable node. A linear model trained from recorded matches adds a score based on features such as same-node pressure and past-origin survival. The difficulty preset changes the weighting and how broadly the AI samples from the ranked moves.

The AI can inspect the full game state, including exact enemy locations, and some scoring rules use that information. Human players see the board through the game's cover and reveal rules. Headless self-play makes moves through the same resolver, refreshes each side's actions and intel on a round loop, and records the result. Its loop has a round cap and skips the live game's occupation settlement. [AI and self-play details](ai-training.md).

## How online play stays in sync

The host serves the compiled web app and provides HTTP endpoints for presence, queue searches, settings, readiness, and match updates. The queue pairs players with the same timer settings. A private room starts when both players are connected and ready through a three-second countdown.

The active player's browser publishes the result of its actions as a game snapshot. The host keeps the latest snapshot and a revision number, rejects stale updates, and lets the other browser poll for changes. The snapshot encoder converts the map and vision collections to JSON and restores them after receipt. The host coordinates the shared state and readiness. Rules and visibility are applied in the browser, and rooms live in memory for the lifetime of the server process. [Browser client](../src/network/onlineClient.ts), [snapshot encoding](../src/network/gameSnapshot.ts), and [Node host](../scripts/host.mjs).

## Source map

| Area | Where to look |
| --- | --- |
| New matches | [Map generation](../src/engine/mapGenerator.ts), [starting agents and resources](../src/engine/gameFactory.ts) |
| Rules | [Actions and vision](../src/engine/actionResolver.ts), [intel](../src/engine/intelSystem.ts), [occupation](../src/engine/timelineOccupation.ts), [victory](../src/engine/collapseRules.ts) |
| Boards and controls | [Timeline canvas](../src/canvas/TimelineCanvas.tsx), [board drawing](../src/canvas/drawUtils.ts), [action panel](../src/components/ActionPanel.tsx), [terminal commands](../src/engine/terminal.ts) |
| Match and tutorial flow | [App](../src/App.tsx), [game store](../src/store/gameStore.ts), [guided tutorial](../src/tutorial/guidedTutorial.ts) |
| Settings and sound | [Settings screen](../src/components/SettingsScreen.tsx), [soundtrack and effects](../src/config/audio.ts) |
| AI | [Difficulty profiles](../src/engine/aiDifficulty.ts), [model and features](../src/engine/hybridPolicy.ts), [logging](../src/engine/aiTraining.ts), [self-play loop](../src/engine/selfPlay.ts), [learned weights](../src/data/) |
| Multiplayer | [Lobby](../src/components/MatchmakingLobby.tsx), [online client](../src/network/onlineClient.ts), [snapshot codec](../src/network/gameSnapshot.ts), [Node host](../scripts/host.mjs) |

## Build and run

Use Node.js 22.12 or later, or a 20.x release from 20.19 onward. Run `npm ci` from the project folder.

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Vite development server for the browser app. |
| `npm run build` | Type-checks the app and builds the static site into `dist/`. |
| `npm run preview` | Serves an existing production build locally. |
| `npm run host` | Builds the app and starts the Node.js host with the multiplayer API. |
| `npm run selfplay:build` | Builds the Node.js simulator into `.selfplay-dist/`. |
| `npm run hybrid:build` | Builds the Node.js trainer into `.train-dist/`. |
| `npm run selfplay`, `npm run hybrid:train` | Build and run the simulator or trainer. [Command options](ai-training.md). |

The host defaults to port 4173. Set the `PORT` environment variable before starting it to use another port. When the static client and the host are deployed separately, set `VITE_ONLINE_API_BASE` to the backend's base URL at build time, omitting the final `/api`. The client uses the same origin if that variable is unset.

## Publish the browser version

In the repository's GitHub Pages settings, choose **GitHub Actions** as the source. The **Deploy GitHub Pages** workflow runs when changes land on `main` or when dispatched manually. It builds and uploads `dist/`, which contains the compiled scripts the browser needs. The Vite config uses relative asset paths for project URLs such as `/Chronodox/`. To support queue and room play, also run the Node.js host.

The CI workflow runs on pull requests and pushes to `main`. It installs locked dependencies, audits them, and builds the web app, self-play runner, and trainer. Git tracks the source, documentation, audio, and AI weights. Local corpora, dependencies, and generated builds are ignored. [Build scripts](../package.json), [Pages workflow](../.github/workflows/pages.yml), and [CI workflow](../.github/workflows/ci.yml).
