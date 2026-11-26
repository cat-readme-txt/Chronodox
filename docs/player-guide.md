# Chronodox player guide

Chronodox is a turn-based spy game played on three boards at once. Each board represents a timeline. Your agents can capture cities, hide their movements, and jump between timelines at shared nodes. You win by eliminating all of the other side's **past-origin** agents, wherever they are.

[Play in your browser](https://cat-readme-txt.github.io/Chronodox/) · [Back to the README](../README.md)

- [Start playing](#start-playing)
- [Read the board](#read-the-board)
- [Turns and victory](#turns-and-victory)
- [Actions and intel costs](#actions-and-intel-costs)
- [Time travel and paradoxes](#time-travel-and-paradoxes)
- [City control, intel, and rewards](#city-control-intel-and-rewards)
- [Cover and enemy tracking](#cover-and-enemy-tracking)
- [Timeline occupation](#timeline-occupation)
- [Play on two devices](#play-on-two-devices)
- [Settings and sound](#settings-and-sound)
- [Terminal commands](#terminal-commands)
- [Answers to common questions](#answers-to-common-questions)

## Start playing

| Mode | How to start | What happens |
| --- | --- | --- |
| Guided tutorial | Choose **Start Guided Tutorial** or **Tutorial** on the home screen. | Follow the highlighted prompts to select an agent, capture a city, travel, trigger a paradox, use the shop and terminal, and finish with a strike. The tutorial supplies resources for its lessons. |
| Solo | Choose **VS AI**, select a difficulty and turn clock, then choose **Deploy VS AI**. | You play blue (P1). The computer plays red (P2) and takes its moves one at a time so you can see the turn progress. |
| In person | Choose **Local 2P** → **Play in Person**. | Two people share a device. When **Pass the Console** appears, hand the device to the incoming player, who selects **Proceed**. The handoff covers the board and each player has a separate terminal transcript. |
| Online queue | On a server running Chronodox, choose **Local 2P** → **Online Queue**. | The server pairs two people searching with the same timer rule and duration. |
| Private room | On that same server, one player chooses **Host Private Room**. The other enters the six-character code and selects **Join Room**. | Two players share a match across devices. The host sets the clock and both players mark themselves ready. |

**Easy** samples from more possible moves, uses intel operations less aggressively, and is more willing to wait. **Normal**, the default, is more consistent while leaving room for variation. **Hard** usually takes its top-ranked move and favors tactical and intel opportunities more strongly. All three use the same game rules. [How the AI chooses actions](ai-training.md#how-the-computer-chooses-a-move).

**The turn clock** is off by default in **VS AI** and on at 60 seconds for **Play in Person**, **Online Queue**, and **Host Private Room**. Turn it off for untimed play or set an exact whole number from **15 to 600 seconds**. Use the 15- or 30-second adjustment buttons or enter a value in **Exact Seconds** and press Enter. If your clock runs out, every unused action becomes a **Wait** and the turn advances.

In a solo match, **Tutorial** opens a practice scenario. Exit it or choose **Return to Live Op** after the lesson to restore the match. **Return to HQ** leaves an in-person match or, after confirmation, an online match.

### Save and resume a solo match

**Pause to HQ** saves a solo match in the current browser tab. If you just acted, switch your agent selection before pausing. Pausing immediately after a city capture can save the board from before that capture. To resume, choose **VS AI** → **Continue Operation**. Timed matches keep their original clock deadline. **Start New Timeline** replaces the save once you launch the new match.

## Read the board

The Past is purple, the Present is green, and the Future is orange. Blue and red indicate player ownership. A fresh match generates a new set of cities, routes, and shared nodes. Both players begin with one agent in each timeline, in visible positions at opposite sides of the boards. The starting cities are neutral.

| What you see | What it means |
| --- | --- |
| Round city and connecting lines | Each line is a two-way route between adjacent cities in the same timeline. A Move follows one route. |
| Glowing hexagon | A **shared node** links cities across two or three timelines. The linked cities can have different names. Nodes shared by all three timelines have a brighter outline. |
| Blue or red ring around a city | That side controls the city. |
| Dotted highlight around a city | A destination adjacent to your selected agent. |
| Gold dot next to a city | That city has an uncollected reward. Both reward types use the same map marker. |
| Faint red X | A paradox destroyed the city. Its routes and that destination for time travel are gone. |
| Full-color agent marker and an `A1`-style tag | One of your agents or a visible enemy. The colored ring around an agent indicates its origin timeline. |
| Gold diamond badge on an agent | This is a **past-origin** agent or a copy of one. Keep at least one of yours alive. |
| Faded agent marker or `?` with an agent tag | A faded marker shows a last known position. A question mark identifies another possible position for the same agent. |
| P1 and P2 numbers on a board header | The number of agents currently in that timeline, including agents under cover. |

Click the city under one of your agents to select it. Click it again or click empty map space to clear the selection. **Roster** opens the list of your agents and lets you pick a specific one when several share a city. The selection card shows the agent's **origin → current timeline**, its city, cover, and actions left. For example, **PAST → FUTURE** is a past-origin agent operating in the Future. **Past Prime** identifies the original agent you started with. A past-origin copy can appear as **Field Agent** and still count toward survival.

With an agent selected, click a highlighted neighboring city to move. Clicking a city already containing a friendly agent selects that agent on the map. To deliberately move another agent there, use the terminal's `move` command. With no agent selected, click a city or node to inspect it. Hover over an action or intel pool in the command panel for details.

## Turns and victory

- **One round has two turns.** P1 goes first, then P2. On your turn, spend each agent's actions in any order and switch between agents as needed. Each normally has **three actions per round**. Orders take effect as you issue them.
- **The turn ends when you run out of actions.** Select **Pass** and confirm to turn every remaining action into **Wait** and hand over immediately. Terminal Mode gives you about three seconds to advance after the last action before it hands over automatically.
- **Undo is available within your turn.** Use **Undo** or enter `undo` in Terminal Mode while an action is still in the turn's undo history. The history holds up to 24 saved states and clears at the handoff. The guided tutorial disables undo. Some intel purchases can stay paid after undoing them. For example, undoing **Locate** returns the action and leaves the 10 intel spent.
- **At the end of P2's turn**, temporary intel effects wear off, agents collect rewards at their cities, intel income is paid, rewards may appear or grow, and action allowances reset for the next round. Prepared actions and collected action rewards raise that reset amount. Timeline occupation is checked at every handoff.

The win condition follows **origin**, so defeating the enemy's original Past agent is only enough when no past-origin copy survives. For instance, a copy with **PAST → FUTURE** keeps that side in the match. The star and **Alive/Dead** indicator in the top bar track the original Past Prime. Use the diamond badges and the origin field in **Roster** to identify your other past-origin agents.

The live game checks for defeat when a **Strike** resolves. If a paradox or the agent limit eliminates the last past-origin agent, the game may continue until a strike triggers the check. If both sides are out of past-origin agents at that check, the current rules check P1 first and award the match to P2.

The outcome screen shows the round, surviving agent totals, and the reason for victory. Its title reads **Mission Accomplished** for a P1 win and **Mission Lost** for a P2 win, regardless of which side you play. In solo and same-device play, **Start New Timeline** opens a fresh map. In an online match it returns you to HQ, where you can enter the queue or create another room.

## Actions and intel costs

Each action in these tables uses **one action** from the selected agent. Any intel cost comes from that agent's **current** timeline, including the cost of crossing into another timeline.

### Actions on the board

| Action | Intel | Effect |
| --- | ---: | --- |
| **Move** | 0 | Follow one intact route. Usually restores cover as you move. |
| **Wait** | 0 | Stay in the same city and try to regain cover. It can make the opponent's location estimate less certain. |
| **Control** | 0 | Take ownership of the current city, including one held by the other side. The capture is public, exposes your agent, and reveals enemies at that city or its linked node cities. You can use it while an enemy is there. |
| **Strike** | 0 | Attack the current city. A strike can hit an enemy under cover, and a miss still costs the action. If several enemies are present, the strike removes one, preferring **Future-origin**, then **Present-origin**, then **Past-origin**. The upgrade extends this rule to each linked city. |
| **Traverse** | 20 | Choose an intact linked city in another timeline. Forward travel creates a copy. Backward travel relocates the acting agent. |
| **Locate** | 10 | Reveal enemies in the acting agent's current timeline, except agents using Deep Cover. |

### Tactical Shop

Open **Shop** from **Field Actions** to choose an ability. Strike Report, Rapid Recon, and Encryption apply to your side across timelines and expire at the round boundary. Deep Cover applies to one agent. Prepare Action applies to your whole side on the next round, and the strike upgrade lasts for the match.

| Purchase | Intel | Effect |
| --- | ---: | --- |
| **Deep Cover** | 20 | Protects the selected agent from Locate and the usual reveal when entering enemy-controlled cities. Use it before traversing into a timeline held by the other side to avoid forced exposure on arrival. It also clears forced exposure on an agent already in that timeline. A visible agent can use Move or Wait to attempt to hide again. Deep Cover expires at the end of the round. |
| **Strike Report** | 10 | When an enemy strike eliminates one of your agents while the report is active, the attacker is exposed to you. |
| **Rapid Recon** | 40 | Your agents reveal enemies immediately when moving or traversing into contact. Contact can be in the same city or at another city on the same shared node. |
| **Prepare Action** | 40 | Banks **one extra action for every surviving agent on your side** at the next round reset. Multiple purchases and extra-action rewards add together. |
| **Encryption** | 25 | Replaces named intel-purchase notices in the enemy feed with a generic notice. Your own feed still shows the names. Traversal alerts, captures, and strike reports still appear under their usual rules. |
| **Multi-Strike Upgrade** | 15 | A one-time purchase for your whole side. Each later Strike at a shared node attacks the city you are in and its other intact linked cities. One enemy can be eliminated per city hit. At a regular city, the target is still just that city. |

## Time travel and paradoxes

### Traverse through a shared node

1. Move onto a shared node, keep at least one action, and have at least **20 intel in the timeline you are leaving**.
2. Choose **Traverse**. The picker shows which other timelines have an intact city at that node. A Past–Future node, for example, can connect those two boards directly. A node may have fewer usable links after a paradox.
3. Choose the destination. Your opponent receives a traversal alert with the shared node and destination timeline.

| Direction | What changes |
| --- | --- |
| **Forward**, such as Past → Present or Past → Future | The original agent remains where it is. A new agent with the same **origin timeline** appears at the linked destination with **zero actions** to start. It can act once its budget refreshes. If the original had Deep Cover, the copy inherits it for the rest of the round. |
| **Backward**, such as Future → Present or Present → Past | The acting agent moves into the earlier timeline and keeps its origin and remaining budget after paying for the action. An agent originally from the Future is still Future-origin when standing in the Past. |

### Paradoxes

A paradox happens when **two agents from the same side and the same origin timeline** end up in **the same city on the same board**. A Move or a Traverse can cause one. It permanently destroys the city and every route connected to it. Everyone in that city is eliminated, including enemies and agents from other origins. The other cities at the same shared node survive, so their remaining links can still be used.

Suppose your Past Prime sends a copy through a node to the Future. If you repeat that jump while the first copy still occupies the Future city, both copies and anyone else there are destroyed. The Past Prime survives back at the departure city. Move the first copy to a different city before repeating the jump if you want both to live. Two friendly agents from different origins can share a city safely, and presence in separate timelines at the same node is safe on its own.

### The three-agent stability limit

If forward copying leaves you with more than three agents in the destination timeline, the game removes your oldest agent there. Age is based on when the agent was created, so the removal can cost you an original and can happen elsewhere on the board. If the arrival triggers a paradox, the paradox resolves in place of this check. A backward jump can put more than three of your agents in one timeline without triggering the stability check.

## City control, intel, and rewards

Each player starts with **10 intel in each timeline**. You spend from and earn into each pool separately, and unused intel carries over. At the round boundary a timeline where you have a surviving agent gives you **2 base intel plus 2 per intact city you control there**. With two controlled cities and an agent in the Present, for example, you earn 6 Present intel. If all your agents leave that timeline, income there stops until you return. Your controlled cities stay yours until the other side takes them or a paradox destroys them.

Rewards may appear after a round. At each round reset there is a **30% chance** for one reward to appear on an intact city without a reward. When one spawns, it has a **70% chance** of being an intel cache and a **30% chance** of being an extra action.

| Reward | What you get |
| --- | --- |
| **Intel cache** | Starts at **10 intel**. As it goes uncollected it gains **10 per round**, up to **30**. The payment goes into the timeline where the agent collects it. |
| **Extra action** | Adds **one action to each of your surviving agents** for the next round, even those in other timelines. |

To collect a reward, finish the round with an agent on that city. Moving through earlier in the round leaves it on the board. City ownership is independent of collection. If both players still have an agent there when rewards are collected, the game processes P1 first. Newly spawned rewards are available to collect at the following round boundary.

## Cover and enemy tracking

Your own agents are always visible to you. A hidden enemy is represented by a last known position and other possible cities when the game has that information. Those markers can spread to nearby cities as the enemy acts under cover. Traversal updates the estimates around shared nodes, and the board headers still show how many agents are in each timeline. Use these clues to decide where to spend intel on Locate.

- **Move** and **Wait** usually allow an agent to get back under cover. Moving into an enemy-controlled city exposes an agent without Deep Cover. An agent forced into the open on entering an enemy-held timeline stays exposed while moving or waiting there, until they leave it or use Deep Cover.
- **Control** exposes the agent capturing a city and immediately reveals enemies in contact with it. At turn boundaries, the game checks for contact at the same city or at different cities on the same shared node, as well as enemies inside your controlled cities. **Rapid Recon** gives you the contact reveal immediately on a Move or Traverse.
- **Deep Cover** protects against Locate, exposure from enemy-controlled cities, and forced exposure on entering a held timeline. Direct contact and a defender's Strike Report can still reveal an agent with Deep Cover. The ability changes who can see an agent. A strike can still hit that agent if it reaches the right city.
- **FEED** shows recent events for your side. Look there for city captures, traversal alerts, strikes, eliminations, paradoxes, occupation bonuses, and intel purchases. Some events also appear as short alerts on the board. **Encryption** obscures individual purchase names in the opponent's feed.

## Timeline occupation

You hold a timeline when your side has **at least one agent there**, the other side has **no agents there**, and it controls **no intact cities** there. Neutral cities can remain. Use **Control** to capture cities that would otherwise block the hold.

1. Finish your turn in sole control of the timeline.
2. Finish the opposing turn in sole control as well. The game checks who holds the timeline at the end of each turn.
3. At the handoff back to you, earn **20 intel** in that timeline and **one extra action for each of your agents there**. The reward can repeat if you keep the hold across subsequent turns.

The board takes on your side's color when you hold it. If both sides have agents there, it can show a contested background. A rival agent entering a held timeline through a node is exposed unless it entered with Deep Cover. If an enemy captures a city and still controls it after your reply turn, the occupation bonus shuts off and the board returns to a neutral background until the hold can be regained.

City ownership can outlast a retreat. If the other side still controls a city after moving its agents out of the timeline, retake or destroy the city to regain the hold.

## Play on two devices

The public browser version supports modes that run on one device. Online Queue and Private Room use a running Chronodox server. For two people on the same local network, install Node.js and follow the [source setup](../README.md#run-from-source), then use the steps below.

1. On the machine hosting the game, run `npm run host` from the project folder. Leave it running while you play.
2. Open the address printed by the host on both devices. The host machine can use `http://localhost:4173` by default. On the other device use the printed LAN address that points to the host machine.
3. For a private match, the host chooses **Local 2P** → **Host Private Room**. Share the six-character code. The guest enters it under **Join Private Room** and selects **Join Room**. The host becomes P1 and the guest becomes P2.
4. In a private lobby, the host can change the clock and both sides can review it. **Confirm Timer** applies a change and resets both ready flags. Select **Ready** on both devices to start a three-second countdown. **Cancel Ready** can stop the countdown before it finishes.

In **Online Queue**, each player chooses the **Queue Timer** before searching. Pairing compares both the clock toggle and the saved duration. Use matching values on both devices, including the saved duration if you had changed it before turning the clock off. The first queued player in a pair starts as P1. The queue also leads to a lobby where both players must ready up.

The top bar shows the room code and connection state. During the other side's turn, **Remote Focus** can show their selected timeline and agent ID. A guest who leaves a private lobby before the match frees their spot. To leave an active match, select **Return to HQ**, wait five seconds, then choose **Continue to Home**. If the other player leaves during a match, the remaining player can return to HQ from the disconnect prompt. Rooms are kept in the host process's memory and disappear when it stops.

## Settings and sound

Open **Settings** on the home screen or at the top of the board. Brightness ranges from **70% to 130%** and starts at **100%**. Music and sound effects have separate volume sliders, starting at **45%** and **34%**. **Mute All Audio** silences both.

The **Soundtrack Drawer** lets you choose different tracks for the home screen and the mission. The choices are **Starbound Solitude** (default), **Phantom Veil**, **Neon Ghostline**, and **Silent Channel**. Matchmaking has its own staging music and a match-found voice cue. Other cues play for selection, movement, deployment, traversal, invalid actions, paradoxes, and mission success. If the browser waits for a gesture before starting audio, click or press a key on the page.

**Terminal Mode** replaces the right command board with a text console under the map. You can continue selecting agents and moving on the boards. Turn it off in Settings to bring back the command board.

## Terminal commands

Open **Settings**, switch **Terminal Mode** to **Online**, close Settings, and type `help`. The switch turns on the game console. It works during offline matches.

Use `select A1` or `use A1` to select by the tag shown on the board. You can also prefix a command with the tag, or with the current timeline and the tag. For example, `locate` works with a selected agent, `A1 locate` selects the acting agent within the command, and `past A1 locate` also checks that A1 is currently in the Past. Tags can change when an agent is eliminated. `agents past --all` lists the current tags and adds cover and origin details.

### Inspect the game

| Command | What it shows |
| --- | --- |
| `help`, `man <command>` | The command list or usage for one command. |
| `status`, `intel` | Match round, turn, mode and selection, or just your timeline intel pools. |
| `agents [period] [--all]` | Your agents in the named or selected timeline. `--all` expands the details for each agent. |
| `map [period]` | City names, node IDs, city control, and destroyed cities. |
| `ls [period-or-city]` | Your roster for a period, neighbor names for a city, or the selected agent's city and its neighbors when used on its own. |
| `routes [city]`, `node [city]` | Intact routes out of a city, or the cities on the same shared node, including destroyed links. Without a city name these use the selected agent's location. |
| `scan` | Selected agent, cover, city, neighboring routes, and visible enemy count in its timeline. |
| `locate-report` | Enemy agents already revealed to your side. Use `locate` to spend intel on a new reveal. |
| `tail [n]`, `killfeed` | Recent visible notifications (five by default) or just eliminations, paradoxes, and collapses. |
| `grep <text>`, `history` | Search the transcript and visible notifications, or list recent commands. |
| `queue` | Pending turn, pass, and traversal prompts, AI activity, and how many undos are available. |
| `pwd`, `whoami`, `date`, `uname` | Current game context, console identity, browser time and round, or console version. |
| `echo <text>`, `clear` | Print a line in the console or clear the transcript. |

### Issue orders

| Command | What it does |
| --- | --- |
| `select [period] <agent>`, `use <agent>` | Set the acting agent. Use `A1`-style tags or agent IDs. The console also accepts one-based roster numbers, scoped to the timeline when you specify one. |
| `cd <period>` | Change the console's timeline context for lookups. It leaves the agent where they are. |
| `move <city name>` | Move along one route. Enter the destination's name as shown by `routes`. `mv` is an alias. |
| `wait`, `control`, `strike`, `locate` | Use the corresponding field action. |
| `traverse <period>` | Travel from a shared node into the named timeline. `travel` also works. |
| `deep-cover`, `strike-report`, `recon`, `prepare`, `encryption`, `multi-strike` | Make the corresponding purchase. `multi-strike` buys the upgrade. Use `strike` to attack. |
| `pass` | End your turn by waiting all remaining actions. Confirm with `y` or `yes`. |
| `undo`, `abort`, `repeat` | Revert the latest action in the current turn, cancel pending console state, or run the latest repeatable command again. |

The timeline shortcuts are `p` for Past, `pr` or `now` for Present, and `f` for Future. The shop also accepts `deepcover`, `strikereport`, `rapid-recon`, `rapidrecon`, `prepare-action`, `strike-upgrade`, and `upgrade-strike`.

Use **Up/Down** for command history. **Tab** completes a clear suggestion or fills the common prefix when several suggestions match. **Ctrl/Command+A** moves to the start of the line and **Ctrl/Command+E** moves to the end. **Ctrl+U** removes text before the cursor and **Ctrl+K** removes text after it.

Inspection commands can be combined with `|` for filtering, `;` for a sequence, `&&` to run the next command on success, and `||` to run it on failure. For example, `tail 20 | grep paradox` filters your recent notifications. Enter game actions as individual commands.

The shell also contains developer commands for local game-rule experiments, including `su`, `sudo`, `passwd`, `add`, and `handoff`. Type `man` followed by the command name to view its usage. These commands operate within the game instance, and using `sudo` or `su` marks the recording ineligible for clean AI training. The `selfplay` and `training` commands run computer matches and manage the browser's training archive. [AI training commands](ai-training.md#record-matches-in-the-browser).

## Answers to common questions

- **Why is Traverse unavailable?** Select an agent standing on a shared node. Check for an intact destination, one remaining action, and 20 intel in the departure timeline.
- **Why did the agent I just created have no actions?** Forward travel creates a copy with zero actions. It gets its action allowance at the round reset.
- **Why did I miss a strike?** A question mark or ghost is only a lead. A basic strike hits the exact city you occupy. Across a shared node, buy the upgrade first.
- **Why did a controlled city pay no intel?** Keep an agent somewhere on that same board at the round boundary. The city itself can be empty.
- **Why hasn't the occupation bonus arrived?** You need the only agents in that timeline, with no enemy city control, through the end of the other player's turn.
- **Why is the queue taking a while?** Both players need to be searching on the same host with identical clock settings. A private room code connects you directly to a friend on that host.
- **Where are my action buttons?** If the terminal is open, disable **Terminal Mode** in **Settings** to restore the command panel.
