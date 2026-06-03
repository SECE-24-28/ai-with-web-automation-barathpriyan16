# Gemini Chatbot

A web-based AI chatbot built with Express and the Google Gemini API. The app serves a polished chat interface from the `public` folder and streams Gemini responses through a backend API endpoint.

## Features

- Gemini-powered chat responses
- Streaming response support
- Image input support
- Voice input and text-to-speech controls
- Configurable model, temperature, and system instruction
- Local chat storage in the browser

## Tech Stack

- Node.js
- Express
- Google Generative AI SDK
- HTML, CSS, and JavaScript

## Setup

Install dependencies:

```bash
npm install
```

Create a `.env` file from the example:

```bash
cp .env.example .env
```

Add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
```

## Run

Start the server:

```bash
npm start
```

For development with automatic reload:

```bash
npm run dev
```

Open the app in your browser:

```text
http://localhost:3000
```

## Project Structure

```text
.
├── public/
│   ├── app.js
│   ├── index.html
│   └── style.css
├── server.js
├── package.json
├── package-lock.json
├── .env.example
└── .gitignore
```

## Notes

- Keep your real `.env` file private.
- `node_modules` is ignored and should be installed locally with `npm install`.
