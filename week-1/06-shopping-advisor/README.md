# 06 Shopping Advisor

## Setup
```
# from the repo root (one shared install)
npm install
cp .env.example .env   # add your keys
npm run w1:06
```

## Endpoint
`POST /shopping/chat` on `http://localhost:3000`

```
curl -X POST localhost:3000/shopping/chat -H 'Content-Type: application/json' -d '{"prompt":"Recommend an available 16GB laptop within 60000"}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

Bonus `calculate_bundle`: e.g. prompt "Can I buy an ASUS Vivobook, a Logitech Mouse and a Mechanical Keyboard within 60000?" totals the prices in JS and checks the budget.

## Tests
```
# server running in one terminal, then from the repo root:
sh week-1/test.sh 06
```
Screenshots are in `screenshots/`.
