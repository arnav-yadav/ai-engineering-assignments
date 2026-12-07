# 03 Career Research Assistant

## Setup
```
# from the repo root (one shared install)
npm install
cp .env.example .env   # add your keys
npm run w1:03
```

## Endpoint
`POST /career/analyze` on `http://localhost:3000`

```
curl -X POST localhost:3000/career/analyze -H 'Content-Type: application/json' -d '{"targetRole":"Backend Developer","currentSkills":["JavaScript","Node.js"],"experienceLevel":"Fresher","location":"India"}'
```

Success: HTTP 200 `{"response": "..."}`. Invalid input: 400. AI failure/empty answer: 502.

Optional field: `"weeksAvailable": 8` (integer 1-52) adapts the roadmap length.

## Tests
```
# server running in one terminal, then from the repo root:
sh week-1/test.sh 03
```
Screenshots are in `screenshots/`.
