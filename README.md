# Shadow Raiders Online — Online prototype 0.2

Node.js web app for a small friends-only prototype. It can be deployed as a public web service.

## Run locally (Windows)
1. Install Node.js 18 or newer.
2. Extract this folder.
3. Open PowerShell in this folder.
4. Run `npm.cmd install` (first time only).
5. Run `npm.cmd start`.
6. Open `http://localhost:3000`.

Keep the PowerShell window open while playing.

## Publish for friends (Render)
This project includes `render.yaml` for Render Blueprint deployment.

1. Create a GitHub repository and upload the contents of this project folder (not the ZIP file itself).
2. In Render, choose **New → Blueprint** and connect that GitHub repository.
3. Render reads `render.yaml`; review the service and choose the Free plan if offered.
4. Start deployment. When it finishes, Render provides an `https://...onrender.com` address.
5. Open that address yourself, create a room, then send the same address and room code to friends.

Render docs: https://render.com/docs/blueprint-spec and https://render.com/docs/free

## Important limitations
- This is an experimental prototype, not a secure public production game. Do not put personal or sensitive information in chat.
- Room data is kept only in server memory. A restart, redeploy, or free-service sleep can erase rooms and ongoing games.
- Render Free services sleep after 15 minutes without inbound traffic and may take about a minute to wake up. They can also restart. This is suitable for testing, not guaranteed always-on play.
- The current game rules, character abilities, cards, and victory conditions are simplified test rules, not a complete official implementation.
- For a durable public release, add a database, stronger player/session authentication, server-side permission checks, reconnect recovery, and full rules validation.
