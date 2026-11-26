# How the Chronodox AI learns

In **VS AI**, the computer uses hand-written rules to rate possible moves, then adjusts those ratings using a small model trained on recorded matches. **Self-play** means letting the computer play both sides of many matches to produce those recordings. Chronodox comes with the trained weights, so you can play without downloading the recordings or running training yourself.

[Player guide](player-guide.md) · [Technical overview](technical-overview.md) · [Back to the README](../README.md)

## How the computer chooses a move

1. List possible actions for agents with actions left. The computer considers the map, nearby enemies, city ownership, rewards, and operations it can afford.
2. Assign each action a rule-based score. A strike with a target is worth more than waiting. Capturing a city or reaching a shared node can also score well.
3. Add a learned adjustment. The model multiplies 59 numerical features by their learned weights and adds them up. Features cover information such as where the acting agent started, control of the destination, nearby allies and enemies, visible and hidden enemies, and paradox risk. The preset and the model file determine how much the learned score matters.
4. Rank and choose an action with the preset's amount of randomness. The computer scores the board again after each move.

| Difficulty | How it plays |
| --- | --- |
| **Easy** | Samples among up to six candidates at a time, weights the learned score and intel operations less strongly, and is more willing to wait. |
| **Normal** | The default. Samples among up to two candidates at a time and uses the standard weights. |
| **Hard** | Takes the top-ranked candidate with a small amount of ranking noise. Favors strategic operations and relies more on the learned score. |

Each preset loads its own file. The checked-in files have the same learned coefficients copied from a shared model. Difficulty already changes the rules-based weights, sampling, and the influence of those coefficients. Training on recordings for the three presets can produce separate coefficients. The AI uses exact enemy positions alongside visibility indicators. [Artifact files](../src/data/), [scoring code](../src/engine/actionResolver.ts), [difficulty profiles](../src/engine/aiDifficulty.ts), and [learned model](../src/engine/hybridPolicy.ts).

Wait adds a fixed amount to its starting score. Movement, control, strikes, and traversal use the field action multiplier, and intel operations use their own. The learned multiplier applies on top of the artifact's blend value. When sampling several candidates, each step down the ranking multiplies the candidate's sampling weight by the decay factor.

| Adjustment | Easy | Normal | Hard |
| --- | ---: | ---: | ---: |
| Field action multiplier | 0.94 | 1 | 1.04 |
| Intel operation multiplier | 0.80 | 1 | 1.12 |
| Wait adjustment | +8 | 0 | −1.5 |
| Learned score multiplier | 0.40 | 1 | 1.18 |
| Ranking noise scale | 4.5 | 0.75 | 0.15 |
| Candidate sampling window | 6 | 2 | 1 |
| Sampling weight decay | 0.72 | 0.18 | 0.01 |

## What gets recorded

Each recording contains the matchup, difficulty if applicable, winner, round count, and actions. Each action has the player, round, acting agent, action type, and any destination city or timeline. It also records a snapshot organized around the acting side, including both sides' intel and agent positions, cover and reveal information, city ownership, routes, shared nodes, destroyed cities, and rewards.

At the end of the match, every action in that recording receives the outcome for its acting side. A win is **+1**, a loss is **−1**, and a recorded draw is **0**. Self-play runs that reach the round limit contribute draw labels. Many different actions can receive the same score because the label measures the eventual match outcome.

Self-play uses the same actions, cover rules, and round income as regular play. It runs without a clock and skips timeline occupation bonuses. The summary averages the final round counter. When a match hits its round limit, the loop moves that counter to the next round before exiting, so an average can read one higher than the cap.

The trainer uses recorded actions from the requested difficulty. It skips recordings marked **tainted**, including those that used the game's `sudo` or `su` tools. Human-versus-human recordings have no AI difficulty and fall outside the current preset training filter. [Recording format and storage](../src/engine/aiTraining.ts).

## Record matches in the browser

Open **Settings** in the game, turn on **Terminal Mode**, and enter these commands in the game console.

| Command | What it does |
| --- | --- |
| `selfplay run 10 hard` | Simulates 10 computer-versus-computer matches and saves the recordings to the browser's archive. With no count it runs 10 matches, up to a maximum of 200 per batch, at up to 40 rounds per match. With no preset it uses the current match setting. |
| `selfplay status` | Shows the last batch, difficulty, wins, draws, average round count, and whether it was saved. |
| `training status` | Shows how many matches and action examples the browser has stored. |
| `training audit` | Shows clean and tainted totals and any taint reasons for the current recording. |
| `training export` | Downloads `chronodox-training-*.json` with all recorded matches and `chronodox-training-clean-*.json` with only clean matches. |
| `training clear` | Empties the saved browser archive. Export first if you want to keep the recordings. |

Use `selfplay-run`, `selfplay-status`, `training-status`, `training-audit`, or `training-export` as aliases. The archive lives in local storage for the browser profile and game address you are using. The game can show a storage warning on the outcome screen if usage is high or a recording fails to save. For bigger batches, run the simulator from a system terminal so it can write straight to disk. [Open Terminal Mode](player-guide.md#terminal-commands).

## Generate matches from a system terminal

Install the project dependencies with `npm ci`, then run self-play from the repository root. Both sides use the chosen preset on the randomized map. The runner prints progress, an estimated completion time, the final win and draw counts, and the output file paths.

```sh
npm run selfplay -- --matches 1000 --difficulty hard --out training-data --prefix run
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--matches` or `-m` | `100` | Number of matches to simulate. |
| `--max-rounds` | `40` | Stop each match after this many rounds if it has no winner. |
| `--difficulty` or `-d` | `normal` | Use `easy`, `normal`, or `hard` for both sides. |
| `--out` or `-o` | `training-data` | Write the batch to this directory. |
| `--prefix` | `selfplay` | Prefix its filenames. Filenames also include the difficulty, timestamp, and match count. |

Each run writes two versions of the same batch. The `.json` file has a batch summary and a list of matches. The `.jsonl` file has one match per line. When preparing trainer input, use **one version per run**. If you train on a directory containing both versions, the trainer reads both and counts every example from that batch twice. Use the clean export alone when adding a browser archive to your training files. `training-data/` is ignored by Git. [Simulator](../scripts/selfplay.ts).

## Train new weights

Pass one file or a directory to the trainer. It reads JSON or JSON Lines. A directory scan reads JSON and JSON Lines files immediately inside the directory. For batches stored in separate subdirectories, train each preset from its subdirectory or collect the files you want into a shared input folder.

To train a single preset into a separate file, replace `path/to/batch.jsonl` with the path printed by the simulator.

```sh
npm run hybrid:train -- --input path/to/batch.jsonl --difficulty hard --output /tmp/chronodox-hard.json
```

To update all three checked-in artifact paths, put clean, labeled data for each difficulty in the input directory and run the trainer without `--output`.

```sh
npm run hybrid:train -- --input training-data
```

| Option | Default | Meaning |
| --- | --- | --- |
| `--input` or `-i` | `training-data` | Match file or directory to read. |
| `--difficulty` or `-d` | `all` | Train `easy`, `normal`, `hard`, or all three. Every requested preset needs usable, clean examples. |
| `--output` or `-o` | `src/data/hybridPolicyArtifact.<difficulty>.json` | Output path for a single preset. The trainer writes to the three preset paths when training `all`. |
| `--epochs` | `8` | Number of passes over the examples. |
| `--lr` | `0.08` | Learning rate for each weight update. |
| `--blend` | `12` | Multiplier saved in the artifact for combining the learned score with the baseline. |

The model is fitted with repeated gradient updates to reduce squared error against the outcome labels. The artifact records the difficulty, feature names, weights, number of examples, training time, and mean squared error on the same examples used to fit it. That error measures fit to the training data. Match strength needs a separate evaluation, such as playing a fixed set of matches against the previous artifact.

To use a newly trained file, place it at that preset's path and restart the development server or rebuild the app. The loader matches weights by feature name, so added features have zero weight in older artifacts until those artifacts are retrained. [Easy weights](../src/data/hybridPolicyArtifact.easy.json), [Normal weights](../src/data/hybridPolicyArtifact.normal.json), [Hard weights](../src/data/hybridPolicyArtifact.hard.json), and [trainer](../scripts/train-hybrid.ts).
