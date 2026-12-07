# ClearCV — AI Resume Analyzer

A hackathon-ready React + Express application that sends a PDF resume and target role to Google's Gemini API and returns a structured review.

## Requirements
- Node.js 20+
- A Gemini API key from Google AI Studio

## Setup
1. Extract this folder and open it in VS Code.
2. In the project root, run `npm install`.
3. Copy `.env.example` to `.env`.
4. Put your key in `.env`:
   `GEMINI_API_KEY=your_actual_key`
5. Run `npm run dev`.
6. Open the Vite URL printed in the terminal (usually http://localhost:5173).

The backend runs on port 5000 and Vite proxies `/api` requests to it.

## Test
- Visit the app.
- Enter a target role such as `Junior Python Developer`.
- Upload a PDF resume (max 8 MB).
- Click **Analyze my resume**.

## Important security notes
- Never commit `.env` or share your API key.
- The key is used only by the backend.
- Uploaded PDF bytes are held in memory for the request and are not written to disk by this demo.
- This is a prototype. Before public production use, add authentication, rate limiting, privacy/consent notices, stronger input controls, and appropriate data retention policies.

## Troubleshooting
- `Gemini API key is not configured`: check the `.env` file is in the project root and restart the server.
- `API key invalid` or quota errors: check the key and the available quota/model access in Google AI Studio.
- If your selected model is unavailable, change `GEMINI_MODEL` in `.env` to a model enabled for your API key.
- If port 5000 is busy, change `PORT` in `.env`.

## Stack
React, Vite, Tailwind-inspired custom CSS, Express, Multer, and Google's `@google/genai` SDK.
