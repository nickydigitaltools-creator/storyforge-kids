# 📚 StoryForge Kids — AI Children's Book Creator

A full-stack AI-powered children's book creator web app built with React-style vanilla JS, Node.js/Express backend, and OpenAI-compatible API.

## Features

- **Feature 1 — AI Book Generator**: Generate complete illustrated children's books with rhyming text, illustration prompts, and page-by-page viewer with flip animation
- **Feature 2 — Chat-Based AI Editing**: Edit specific pages or the whole book using natural language instructions
- **Feature 3 — KDP-Ready PDF Export**: Export print-ready PDFs in 6×9", 8.5×8.5", and 8×10" formats with proper bleed/margins
- **Feature 4 — Social Media Content**: Export carousel ZIPs (1080×1080 PNGs) and HTML slideshows
- **Feature 5 — Publishing Dashboard**: Manage books with one-click links to Amazon KDP, IngramSpark, Smashwords, Canva, Etsy, and Draft2Digital

## Tech Stack

- **Frontend**: Vanilla JS + CSS (no build step required)
- **Backend**: Node.js + Express
- **AI**: OpenAI-compatible API (gpt-4.1-mini)
- **PDF Export**: jsPDF (CDN)
- **ZIP Export**: JSZip (CDN)
- **Storage**: localStorage (client-side persistence)

## Setup

1. Clone the repository
2. Install dependencies: `npm install`
3. Set environment variables:
   ```
   OPENAI_API_KEY=your_api_key_here
   OPENAI_BASE_URL=https://api.openai.com/v1  # optional
   PORT=3000  # optional
   ```
4. Start the server: `npm start`
5. Open `http://localhost:3000`

## Deployment

This app can be deployed to any Node.js hosting platform:
- **Railway**: Connect GitHub repo, set env vars, deploy
- **Render**: Free tier available, set env vars
- **Heroku**: `git push heroku main`
- **Fly.io**: `fly deploy`

## Usage

1. Fill in the book details (title, character, topic, age range, tone)
2. Click "Generate My Book" to create your AI-powered story
3. View the book page-by-page with illustration prompts
4. Use the AI Editor to refine specific pages
5. Export as KDP-Ready PDF or Digital PDF
6. Create social media content (carousel ZIP or HTML slideshow)
7. Publish to your preferred platform via the Dashboard

## License

MIT
