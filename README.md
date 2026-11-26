# Chronodox

Chronodox is a two-sided strategy game about spies operating across the Past, Present, and Future. Capture cities to earn intel, hide your agents' positions, and use shared nodes to travel between timelines. To win, eliminate every enemy agent that originated in the Past, including any copies they sent forward.

[Play Chronodox in your browser](https://cat-readme-txt.github.io/Chronodox/) · [Read the player guide](docs/player-guide.md)

## Pick a mode

| What you want to play | What to choose |
| --- | --- |
| Learn the rules on the board | **Start Guided Tutorial** on the home screen. |
| Play solo | **VS AI**, choose **Easy**, **Normal**, or **Hard**, then select **Deploy VS AI**. |
| Share a screen with a friend | **Local 2P** → **Play in Person**. Hand over the device between turns. |
| Play a friend on another device | Open the same Chronodox host on both devices. Use **Local 2P** → **Host Private Room** or **Join Room** with the six-character code. |
| Find an opponent | On a Chronodox host, open **Local 2P** → **Online Queue**. The queue pairs players on that host with matching turn-clock settings. |

The browser link supports the tutorial, solo matches, and same-device play. The queue and private rooms need the bundled server. [Run a multiplayer host](#run-from-source).

## Your first turn

1. Select one of your agents by clicking its city. Click a highlighted connected city to **Move**. You can also select agents from **Roster**.
2. Use **Control** to claim the city for recurring intel. Taking control exposes your agent. **Move** or **Wait** can restore cover.
3. Switch between your three starting agents as you play. Each has three actions to spend, and each timeline has its own intel supply. Use **Locate** to reveal enemies in the acting agent's timeline, then use **Strike** when you reach the same city.
4. Select **Pass** and confirm to spend your unused actions as **Wait**, or use them all to hand over the turn. Player 1 (blue) goes first each round, followed by Player 2 (red).

Standing on a shared node lets you spend 20 intel to **Traverse**. Going forward leaves the original in place and creates a copy in the destination timeline. Going backward moves the agent that took the action. If two of your agents from the same origin timeline meet in the same city, the paradox destroys that city, its routes, and everyone there.

Keep a timeline under your control through the opponent's turn to gain 20 intel and an extra action for each agent there. Use the **Shop** to protect an agent with Deep Cover, hide your intel purchases, or upgrade your strikes to hit across shared nodes. [Full action list and prices](docs/player-guide.md#actions-and-intel-costs).

## Run from source

Install Node.js 22.12 or later and npm. An existing Node.js 20 install also works from 20.19 onward in the 20.x series. [Node.js downloads](https://nodejs.org/en/download).

Clone the repository and run these commands from its root.

```sh
git clone https://github.com/cat-readme-txt/Chronodox.git
cd Chronodox
npm ci
npm run dev
```

Open the URL printed in the terminal. For play across devices, run `npm run host` in place of `npm run dev`. On the host machine, open `http://localhost:4173` or the address shown in the terminal. The other player opens the host's printed network address on the same local network. [Multiplayer setup and lobby rules](docs/player-guide.md#play-on-two-devices).

## More about the game

- [Player guide](docs/player-guide.md) covers the board, actions and prices, victory and paradox rules, intel and rewards, cover, multiplayer, settings, and terminal commands.
- [How Chronodox works](docs/technical-overview.md) explains map generation, the rules engine, matchmaking, and how to build or publish the game.
- [How the computer opponent learns](docs/ai-training.md) explains the three difficulty presets and how to generate self-play data or retrain the AI. The game ships with the learned weights it needs.

Chronodox began with the idea of adding time travel and paradoxes to a spy strategy game after playing *Two Spies* on iOS. The source code is available under the [MIT License](LICENSE).
