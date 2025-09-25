# Weather Genie

A demo web app that lets users speak in Japanese, retrieves local weather, and gets personalized AI-generated suggestions (for travel, fashion, sports, etc.).

## Features

- Japanese voice input (Web Speech API)
- Weather data via OpenWeatherMap API
- Generative AI suggestions (OpenAI GPT-3.5/4)
- Responsive, simple UI

## Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/owaish7/weather-genie.git
cd weather-genie
```

### 2. Setup Backend

```bash
cd backend
cp .env.example .env # Add your API keys!
npm install
npm start
```

### 3. Setup Frontend

```bash
cd ../frontend
npm install
npm start
```

### 4. Access Web App

Go to `http://localhost:3000` in your browser.

## Customization

- Change the theme (travel, sports, fashion, etc.) in the frontend prompt
- Use any weather API or LLM (just update backend code)

## License

MIT