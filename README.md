# ATS CV Pro (CV Enhancer)

An AI-powered ATS resume builder and enhancer. Paste or upload a CV (`.pdf`, `.docx`, `.txt`) and get:

- An ATS readiness score (0–100) with category breakdown
- Strengths, improvement areas, and section-by-section feedback
- Before/after rewrites of your bullet points using the Google XYZ formula
- Keyword suggestions tailored to a target role or job description
- Live printable white paper resume preview with 3 templates and PDF/Markdown export

## Tech Stack

- **Backend:** Node.js + Express (`server/index.js`), optional Anthropic Claude API with built-in local ATS fallback
- **Frontend:** Vanilla HTML/CSS/JavaScript (`public/`) — responsive white, blue, and green UI
- **File Parsing:** `.pdf`, `.docx`, `.doc`, and `.txt` uploads (up to 15MB)

## Local Setup

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Configure environment (optional)**

   Copy `.env.example` to `.env`. If `ANTHROPIC_API_KEY` is omitted, the built-in local ATS engine runs automatically.

   ```bash
   cp .env.example .env
   ```

3. **Run the server**

   ```bash
   npm start
   ```

4. Open **http://localhost:3000** in your browser.

## Deployment

The repository is ready to deploy on Node hosts and containers:

- **Healthcheck:** `GET /api/health`
- **Render:** Included `render.yaml` blueprint
- **Docker / Cloud Run / Fly.io:** Included `Dockerfile` and `.dockerignore`
  ```bash
  docker build -t ats-cv-pro .
  docker run -p 3000:3000 -e ANTHROPIC_API_KEY=your_key ats-cv-pro
  ```
- **Railway / Heroku / PaaS:** Included `Procfile` (`web: node server/index.js`) and `engines.node >= 18.0.0` in `package.json`

## Project Structure

```text
cv-enhancer01/
├── Dockerfile
├── .dockerignore
├── Procfile
├── render.yaml
├── package.json
├── .env.example
├── server/
│   └── index.js        # Express server, API routes, file parsing, ATS engine
└── public/
    ├── index.html      # Responsive HTML markup
    ├── style.css       # White, blue & green responsive stylesheet
    └── app.js          # Frontend state, markdown rendering, PDF export, chat
```
