# AI Conversational Persona API

A NestJS REST API that retrieves a Last.fm user's listening history and music profile. It provides recent tracks, top artists, the currently playing track, and a combined music profile that other applications can consume.

> **Next Steps:** Implement an LLM orchestration layer that takes a configurable persona prompt and structured output schema to generate context-aware conversational responses and music profile insights for external game clients and applications.
- Retrieve a user's recent tracks.
- Retrieve top artists for a selected time period.
- Check whether a track is currently playing.
- Fetch recent tracks, top artists, and currently playing status together as a music profile.
- Validate and transform query parameters, including limits and supported time periods.

## Tech stack

- **Node.js** and **TypeScript**
- **NestJS** for the application structure and HTTP API
- **Axios** through `@nestjs/axios` and **RxJS** for Last.fm requests
- **class-validator** and **class-transformer** for query validation
- **Last.fm API** as the music data provider

## Requirements

- Node.js (LTS recommended) and npm
- A Last.fm API key and a Last.fm username with listening history

## Getting started

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/diegoparr/ai-conversational-persona-api.git
   cd ai-conversational-persona-api
   npm install
   ```

2. Create a local environment file from the example:

   ```bash
   cp .env.example .env
   ```

3. Set your Last.fm credentials in `.env`:

   ```dotenv
   LASTFM_API_KEY=your_lastfm_api_key
   LASTFM_USER=your_lastfm_username
   ```

4. Start the development server:

   ```bash
   npm run start:dev
   ```

The API listens on `http://localhost:3000` by default. Set `PORT` in the environment to use a different port.

## API endpoints

All endpoints use the `/lastfm` prefix and return JSON.

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/lastfm/tracks` | Recent tracks. Optional `limit` query parameter (1-200, default `50`). |
| `GET` | `/lastfm/top-artists` | Top artists. Optional `limit` (1-200, default `50`) and `period` (default `overall`). |
| `GET` | `/lastfm/currently-playing` | Currently playing track, or `null` if there is none. |
| `GET` | `/lastfm/profile` | Combined profile containing `artists`, `tracks`, and `currentlyPlaying`. |

Supported `period` values for top artists are `overall`, `7day`, `1month`, `3month`, `6month`, and `12month`.

Example requests:

```bash
curl 'http://localhost:3000/lastfm/tracks?limit=10'
curl 'http://localhost:3000/lastfm/top-artists?limit=10&period=7day'
curl 'http://localhost:3000/lastfm/currently-playing'
curl 'http://localhost:3000/lastfm/profile'
```

## Build and production

Build the application and start the compiled server with:

```bash
npm run build
npm run start:prod
```

## License

This project currently declares the ISC license in `package.json`.
