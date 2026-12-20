# DevOps Pipeline Puzzle

[![CI](https://github.com/Pratikvatsh/devops-pipeline-puzzle/actions/workflows/ci.yml/badge.svg)](https://github.com/Pratikvatsh/devops-pipeline-puzzle/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

A browser game that teaches the stages of a DevOps pipeline. Players put six shuffled stages in order, answer a short quiz, and see where they land on a shared leaderboard. A game takes about five minutes, and players join from a phone with just a name, so it's easy to run with a room full of students at a workshop or hackathon.

<p align="center">
  <img src="docs/hero-banner.jpg" width="900" alt="DevOps Pipeline Puzzle banner showing the six stages: Code, Build, Test, Package, Deploy and Monitor" />
</p>

## How a game works

### 1. Put the pipeline in order

The six stage cards start shuffled. Players drag a card, or tap two cards, to swap them. A wrong order gets a hint about the first stage that's out of place. Solving it on the first try earns 20 points, the second try 15, and any later try 10.

<p align="center">
  <img src="docs/pipeline-puzzle.png" width="760" alt="Shuffled pipeline stage cards waiting to be put in order" />
</p>

### 2. Answer the quiz

Next come six questions drawn at random from a bank of 16. They cover Git, CI/CD, Docker, Kubernetes, infrastructure as code and observability. Every answer shows right away whether it was correct, with a short explanation. A correct answer is worth 10 points.

<p align="center">
  <img src="docs/quiz-question.png" width="760" alt="A quiz question with four answer options" />
</p>

### 3. Check the score

The results card shows the score as a percentage along with the game code, and players can download it as a PNG. The leaderboard shows the top 20 scores when you open it. Select **Refresh** to see new results.

<p align="center">
  <img src="docs/results-card.png" width="48%" alt="Results card with the final score and game code" />
  &nbsp;
  <img src="docs/leaderboard.png" width="48%" alt="Leaderboard ranked by score" />
</p>

## Scoring

| Part | Points |
| --- | --- |
| Pipeline | 20 on the first try, 15 on the second, 10 after that |
| Quiz | 10 per correct answer, 6 questions |
| Total | 80 |

## Design notes

The server decides every point. The browser only sends the player's stage order and chosen answers, and the Node.js server checks them and keeps the score, so editing the page in the browser's dev tools can't change a result. The [duplicate answer test](tests/api.test.js#L240) sends the same answer several times in parallel and checks that the question only scores once.

Stage order and question selection use a Fisher-Yates shuffle driven by `crypto.randomInt`, and each game gets a random code such as `GAME-3F9A1C`.

A player who refreshes mid-game carries on where they left off, because the session is kept in `sessionStorage`.

The front end is plain HTML, CSS and JavaScript in `public/`, with no framework and no build step.

Game state and the leaderboard live in Supabase (PostgreSQL). For local play or a one-off event, `USE_MEMORY_STORE=true` keeps everything in memory instead, and it's gone when the server stops.

## Run it locally

You need Node.js 22 or newer for the Supabase client. CI tests on Node 22 and 24.

```bash
git clone https://github.com/Pratikvatsh/devops-pipeline-puzzle.git
cd devops-pipeline-puzzle
npm ci
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
```

To play without Supabase, set `USE_MEMORY_STORE=true` in `.env`. Then start the server and open http://localhost:3000:

```bash
npm start
```

`npm run dev` restarts the server when files change. `npm test` runs 8 API tests that cover a full game, the scoring rules, input validation and the leaderboard. They use the in-memory store and need no network.

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Pratikvatsh/devops-pipeline-puzzle)

`render.yaml` describes a free Render web service that uses the in-memory store. Scores reset whenever the service restarts, so connect Supabase if the leaderboard needs to last.

## Persistent leaderboard with Supabase

1. Create a Supabase project.
2. Open the SQL Editor and run the contents of `supabase/schema.sql`.
3. Copy the project URL and a secret key (Settings → API Keys).
4. Put them in `.env`, or in the service's environment settings on Render:

   ```env
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=sb_secret_...
   USE_MEMORY_STORE=false
   ```

5. Restart the server. The startup log should end with `(store: supabase)`.

## Project structure

```text
devops-pipeline-puzzle/
├── public/                # the game UI: index.html, styles.css, app.js
├── src/
│   ├── config.js          # scoring rules
│   ├── controllers/       # answer checking and scoring
│   ├── data/              # pipeline stages and the 16-question bank
│   ├── db/                # in-memory and Supabase stores
│   ├── routes/            # /api/game and /api/leaderboard
│   └── utils/             # shuffle, game codes, HTTP errors
├── supabase/schema.sql    # tables with row-level security
├── tests/api.test.js      # API tests (node --test)
├── docs/                  # images for this README
└── render.yaml            # Render blueprint
```

## Customising

To use your own questions, edit `src/data/quizQuestions.js`. Stage names, descriptions and hints are in `src/data/pipelineStages.js`, and the scoring rules are in `src/config.js`.

## License

MIT. See [LICENSE](LICENSE).
