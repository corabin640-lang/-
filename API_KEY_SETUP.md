# Nishi AI — Simple setup

1. Open `config/api-key.js`.
2. Replace AQ.Ab8RN6LTxrEi3lqn6rEW4Xc3DZqCFa8H4vJg7y3SKO6Dpi36nw with your Gemini API key.
3. Keep the GitHub repository **Private**.
4. Deploy the repository on Render.
5. Render start command: `npm start`.

No admin login is required. Anyone with the website URL can use this shared chat.

Important: the API key is stored in server-side code, not sent to the browser. However, anyone who can read the GitHub repository can read the key. Do not use a public repository.

For persistent chat history on Render, attach a persistent disk mounted at `/data` and set `DATABASE_PATH=/data/nishi.sqlite`.
