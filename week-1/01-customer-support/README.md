# 01 Customer Support Assistant

## Setup
```
# from the repo root (one shared install)
npm install
cp .env.example .env   # add your keys
npm run w1:01
```

## Endpoint
`POST /support/reply` on `http://localhost:3000`

```
curl -X POST localhost:3000/support/reply -H 'Content-Type: application/json' -d '{"customerName":"Rahul","complaint":"I received a damaged product yesterday.","tone":"professional"}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

## Tests
```
# server running in one terminal, then from the repo root:
sh week-1/test.sh 01
```
Screenshots are in `screenshots/`.
