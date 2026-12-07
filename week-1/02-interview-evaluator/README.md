# 02 Interview Feedback System

## Setup
```
# from the repo root (one shared install)
npm install
cp .env.example .env   # add your keys
npm run w1:02
```

## Endpoint
`POST /interview/evaluate` on `http://localhost:3000`

```
curl -X POST localhost:3000/interview/evaluate -H 'Content-Type: application/json' -d '{"topic":"JavaScript","difficulty":"beginner","question":"What is a closure?","candidateAnswer":"A function inside another function."}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

## Tests
```
# server running in one terminal, then from the repo root:
sh week-1/test.sh 02
```
Screenshots are in `screenshots/`.
