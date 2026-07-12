# WC26 Predictor 🏆

Built for the 2026 World Cup. Predict scores, earn points, talk shit on the leaderboard.

Live with 50+ users → **wc-predictor-f9b48.web.app**

---

## How it works

- Create a private league, share a 6-letter code with your friends
- Predict the scoreline for every World Cup match
- Bonus points for first team to score, first goalscorer, and underdog picks
- Picks lock 30 mins before kickoff — no cheating
- Everyone's picks revealed once locked so you can see who picked what
- Leaderboard updates automatically after each game
- Filter by match week to see who won each round

---

## Stack

React · Firebase · API-Football · Node.js · GitHub Actions

---

## Scoring

| Event | Points |
|---|---|
| Correct result | 4 pts |
| Exact scoreline | 9 pts |
| Correct goals per team | +1 pt each |
| First team to score | +2 pts |
| First goalscorer (FW) | +4 pts |
| First goalscorer (MF) | +5 pts |
| First goalscorer (DEF/GK) | +6 pts |
| Underdog scoreline (<15% picked it) | +2 pts |
| Underdog scorer (<5% picked them) | +2 pts |

---

## Run it locally

Need Node.js, a Firebase project, and an API-Football key.

```bash
git clone https://github.com/alejojad/wc26-predictor.git
cd wc26-predictor
npm install
cp .env.example .env  # fill in your keys
npm run dev
```

---

## Data pipeline

Cron job runs every hour, fetches results from API-Football, recalcs leaderboards automatically.

```bash
npm run fetch  # need serviceAccount.json from Firebase
```
