# SayItWhole — Backend

A REST API built with Node.js and Express that connects
a React frontend to the OpenAI API for AI-powered
sentence completion.

## Features

- REST API development with Express
- OpenAI API integration
- Asynchronous HTTP communication
- JSON request and response handling
- Environment variable configuration
- CORS middleware and error handling

## Tech Stack

Node.js | Express | JavaScript | Axios | OpenAI API

## API Endpoint

POST /api/chat

Request:

```json
{
  "text": "Artificial intelligence can"
}
```

The API returns the generated text in a JSON response.

## Installation

```bash
git clone https://github.com/Majidoy/openai-backend.git
cd openai-backend
npm install
```

Create a local `.env` file containing:

```env
OPENAI_API_KEY=your_api_key
```

Start the server:

```bash
node server.js
```

The API runs on http://localhost:5000.

## Frontend Repository

https://github.com/Majidoy/openai-frontend

## Project Status

Educational prototype developed in 2023.
The legacy OpenAI integration requires modernization
before production use.
