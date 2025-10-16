# 🚀 HNG-13: STAGE 0 (#track_backend)

## Dynamic Profile Endpoint API

### A profile endpoint that returns my profile information along with a dynamic cat fact fetched from an external API.

## 💡 Features

- Working with third party APIs
- Working with JSON data
- Appropriate error handling
- Backend rate limiting

## 💼 Tech Stack

- Backend: Node.js/Express
- Rate limiter: express-rate-limit
- External API: Cat fact API

## 🔧 Setup Guides

1. Clone the GitHub repository

   ```bash
   git clone https://github.com/Jamal-09/hng_stage_0.git
   ```

2. Install dependencies

   ```bash
   npm install
   ```

3. Declare environment variables

   ```bash
   PORT="your preferred port -> e.g 3000"
   ```

4. Start the development server

   ```bash
   cd hng_stage_0
   node server.js
   ```

## 🔗 Endpoints

1. URL endpoints

   ```bash
   GET /       ->  index endpoint
   GET /me     ->  profile endpoint
   ```

## 📃 Response format

1. JSON response format

   ```json
       GET /
       {
           "status": "success",
           "message": "Welcome to my dynamic profile API"
       }

       GET /me
       {
       "status": "success",
       "user": {
           "email": "napg.adekunle@gmail.com",
           "name": "Jamal Ademola",
           "stack": "Node.js/Express"
       },
       "timestamp": "2025-10-15T19:35:01.868Z",
       "fact": "A group of cats is called a “clowder.”"
       }
   ```

## 🔥 Live demo endpoint

- **https://hngstage0-production-aea4.up.railway.app/**

## 📬 Contact

Connect with me:

- 📧 Email: napg.adekunle@gmail.com
- 🌈 Slack: Jamal-09

### Built with 💻 & ❤️ by Jamal
