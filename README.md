# Pirate Land (web, 2022)

**An online multiplayer, Battleship-style family game.** Pirate crews take turns firing at each other's island grid, live, with friends and family.

🏆 **A winning project at the DataStax AstraDB Build-a-thon (2022).**

🎬 **Demo video:** [Astra DB's Build-A-Thon | Demo Day | ‪@DataStaxDevs‬](https://youtu.be/H_R9E3--NLk?t=1840)

> **Now on Android.** Pirate Land has been rebuilt as a mobile game with multiplayer, and it's live on Google Play.
>
> 📱 **[Get it on Google Play](TODO-play-store-link)** · 🌐 **[pirateland.surajvijayan.dev](https://pirateland.surajvijayan.dev/)**
>
> This repo is the original 2022 web version.

## Screenshots (production app)

<!-- Add 3 to 4 Play Store screenshots in docs/screenshots/ and keep these paths -->
<p>
  <img src="docs/screenshots/01-home.png" width="200" alt="Pirate Land home screen">
  <img src="docs/screenshots/02-lobby.png" width="200" alt="Multiplayer lobby">
  <img src="docs/screenshots/03-island.png" width="200" alt="Island grid during a game">
  <img src="docs/screenshots/04-scoreboard.png" width="200" alt="Scoreboard after a game">
</p>

## What the web version does

- **Accounts:** sign up, sign in, edit your profile
- **Lobby:** host a game or join one, and pick your team
- **Real-time play:** every move syncs live to all players over WebSockets
- **Chat:** a world chat plus a private chat for each team
- **Scoreboards** and a history of past games

## How it's built

| Repo | Role |
|---|---|
| **pirate-land-web** (this repo) | React and TypeScript client |
| [pirate-land-server](https://github.com/its-me-sv/pirate-land-server) | Node.js, Express and Socket.IO server on Cassandra (AstraDB) |

- **Real time:** Socket.IO events for hosting, joining, leaving and updating games
- **Data:** 8 Cassandra tables (users, tokens, sockets, games, teams, boards, messages, scoreboards)

## Run it locally

```bash
git clone https://github.com/its-me-sv/pirate-land-web.git
cd pirate-land-web
npm install
npm start
```

Run [pirate-land-server](https://github.com/its-me-sv/pirate-land-server) next to it, and point the API URL in `src/contexts/api.context.tsx` at your server.

## Tech stack

React · TypeScript · styled-components · React Router · Socket.IO · Node.js · Express · Apache Cassandra (AstraDB)
