# 04 University Helpdesk Agent

## Setup
```
# from the repo root (one shared install)
npm install
cp .env.example .env   # add your keys
npm run w1:04
```

## Endpoint
`POST /helpdesk/chat` on `http://localhost:3000`

```
curl -X POST localhost:3000/helpdesk/chat -H 'Content-Type: application/json' -d '{"prompt":"When are exams and fees due?"}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

## Tests
```
# server running in one terminal, then from the repo root:
sh week-1/test.sh 04
```
Screenshots are in `screenshots/`.
