# API Rate Limiting

## Objective
Implement API rate limiting to prevent abuse and improve API security.

## Technologies Used
- Node.js
- Express.js
- express-rate-limit

## Features
- Limits each client to 5 requests per minute.
- Returns an error when the limit is exceeded.
- Protects API endpoints from excessive requests.

## How to Run
1. Install dependencies:
   npm install

2. Start the server:
   npm start

## Testing
- First 5 requests: Successful
- 6th request: "Too many requests. Try again after one minute."