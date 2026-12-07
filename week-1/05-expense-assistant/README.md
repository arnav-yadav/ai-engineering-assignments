# 05 Expense Assistant

## Setup
```
# from the repo root (one shared install)
npm install
cp .env.example .env   # add your keys
npm run w1:05
```

## Endpoint
`POST /expenses/chat` on `http://localhost:3000`

```
curl -X POST localhost:3000/expenses/chat -H 'Content-Type: application/json' -d '{"prompt":"Where do I spend the most and how much budget is left?"}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

Bonus `add_expense`: send `"confirmAddExpense": true` along with a prompt like "add 500 for food" to authorize it. Without it, the tool refuses (checked in code, not by the model). Added expenses live in memory and reset on restart.

## Tests
```
# server running in one terminal, then from the repo root:
sh week-1/test.sh 05
```
Screenshots are in `screenshots/`.
