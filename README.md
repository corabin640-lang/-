# Nishi AI — Direct Chat Edition

No admin login. Open the deployed URL and start chatting.

## API key
Edit `config/api-key.js` and paste your Gemini API key. Keep the GitHub repository private.

## Render
- Runtime: Node.js 20+
- Build command: `npm install`
- Start command: `npm start`
- Optional persistent disk: mount `/data`, set `DATABASE_PATH=/data/nishi.sqlite`.

The chat and memory are shared among all visitors to the URL. Anyone can use the service, so protect the URL and monitor Gemini usage.
