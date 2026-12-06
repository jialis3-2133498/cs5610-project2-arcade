# Jiali Sheng's Arcade

A web arcade built with Svelte 5 and SvelteKit 3 for CS5610 Web Development — Project 3: Multiplayer Battleship.

This project extends the previous arcade by introducing a multiplayer Battleship game with user authentication, persistent game state, and a REST API. It also retains the 2048 game from Project 2 and the mini crossword puzzle from Project 1.

## Live Website

- [Play Jiali Sheng's Arcade](https://cs5610-project3-arcade.onrender.com/)
- [Backend API](https://cs5610-project3-arcade-api.onrender.com/)

Both services are deployed on Render. The free instances may take additional time to start after a period of inactivity.

## Features

### Multiplayer Battleship

- Two-player Battleship games with 10 × 10 boards.
- Random placement of five ships for each player.
- User registration, login, and logout.
- A game lobby displaying waiting games and active games belonging to the current user.
- Game creation, joining, and resuming.
- Turn-based gameplay with server-side shot validation.
- Visual indicators for ships, hits, misses, and sunk ships.
- Hidden opponent ship positions until they are hit.
- Automatic winner detection when all opposing ships are sunk.
- Persistent game state stored in MongoDB.
- Manual game refresh and automatic polling every 15 seconds in the game room.
- Keyboard-accessible board cells and descriptive accessible labels.

### 2048

- A 4 × 4 game board with directional tile movement and merging.
- Keyboard arrow controls and on-screen directional buttons for touch devices.
- Score tracking and a best score saved in browser local storage.
- Random tile spawning after valid moves.
- A New Game button to restart the game.
- Win detection at 2048, with an option to continue playing.
- Game-over detection when no valid moves remain.

### Mini Crossword Puzzle

- A crossword puzzle migrated from Project 1 into Svelte.
- Interactive letter-entry cells with Across and Down clues.
- A Clear button to reset the puzzle.
- Responsive layout for mobile and desktop screens.

### Website

- Home, Crossword, About, Contact, 2048, and Battleship pages.
- User registration and login pages.
- Shared navigation, layout, and button components.
- Responsive design for different screen sizes.
- Accessibility features, including keyboard interaction, accessible labels, and live status announcements.

## Technologies

### Frontend

- Svelte 5
- SvelteKit 3
- JavaScript and JSDoc
- HTML and CSS
- Vite
- SvelteKit Node Adapter

### Backend

- Node.js
- TypeScript
- Hono
- MongoDB Atlas
- bcrypt
- Database-backed session authentication

### Development and Deployment

- npm
- Git and GitHub
- Prettier
- ESLint
- Svelte Check
- Chrome Lighthouse
- Render

## Application Architecture

The application consists of three repositories:

| Repository  | Responsibility                                         |
| ----------- | ------------------------------------------------------ |
| arcade      | SvelteKit frontend and server-side API communication   |
| arcade-api  | REST API, authentication, and authoritative game state |
| arcade-core | Shared game logic for 2048 and Battleship              |

The browser communicates with the SvelteKit application. SvelteKit server-side functions communicate with the Hono REST API, which accesses MongoDB Atlas.

Game state and gameplay validation are managed by the backend. Passwords are hashed using bcrypt, and authentication uses database-backed sessions with HTTP-only cookies.

## Related Repositories

- [Arcade Frontend](https://github.com/jialis3-2133498/cs5610-project2-arcade)
- [Arcade API](https://github.com/jialis3-2133498/cs5610-project3-arcade-api)
- [Arcade Core](https://github.com/jialis3-2133498/cs5610-project2-arcade-core)

## npm Package

The shared game logic is provided by my separately published npm package:

[@jialisheng/arcade-core](https://www.npmjs.com/package/@jialisheng/arcade-core)

Version: `0.2.0`

The package provides core functions for 2048 tile movement, merging, scoring, and tile spawning. It also provides Battleship functions for board creation, random ship placement, shot validation, immutable board updates, and game completion detection.

Separating game logic from the frontend and backend makes it easier to test, maintain, and reuse.

## Installation and Local Development

### Prerequisites

- Node.js 24
- npm
- A running Arcade API instance

### Installation

Clone the repository:

```bash
git clone https://github.com/jialis3-2133498/cs5610-project2-arcade.git
cd cs5610-project2-arcade
```

Install dependencies:

```bash
npm ci
```

Create a local environment file:

```bash
cp .env.example .env
```

Set the backend API URL in `.env`:

```text
API_BASE_URL=http://localhost:3000
```

Follow the Arcade API repository's README to configure and start the backend.

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

## Testing and Building

Format the source code:

```bash
npm run format
```

Check code formatting and linting:

```bash
npm run lint
```

Check the Svelte project for errors and warnings:

```bash
npm run check
```

Build the application:

```bash
npm run build
```

Run the production build locally:

```bash
PORT=4173 ORIGIN=http://localhost:4173 node --env-file=.env build
```

The core game logic is tested separately in the `arcade-core` package using the Node.js test runner.

The shared package contains 58 passing unit tests covering both 2048 and Battleship.

## Deployment

The frontend and backend are deployed as separate Render Web Services.

The frontend uses `@sveltejs/adapter-node` to generate a Node.js server.

Frontend build command:

```bash
npm ci --include=dev && npm run build
```

Frontend start command:

```bash
node build
```

Required frontend environment variables:

- `API_BASE_URL`: URL of the deployed backend.
- `ORIGIN`: URL of the deployed frontend.

Database credentials are configured separately in the backend environment and are not stored in the frontend repository.

## Project Structure

```text
src/
├── lib/
│   ├── components/
│   └── state/
├── routes/
│   ├── 2048/
│   ├── about/
│   ├── contact/
│   ├── crossword/
│   ├── games/
│   │   └── battleship/
│   │       ├── [game_id]/
│   │       │   ├── +page.server.js
│   │       │   └── +page.svelte
│   │       ├── +page.server.js
│   │       └── +page.svelte
│   ├── login/
│   ├── logout/
│   ├── register/
│   ├── +layout.js
│   ├── +layout.server.js
│   ├── +layout.svelte
│   └── +page.svelte
├── app.css
├── app.d.ts
├── env.js
└── hooks.server.js
```

## Accessibility and Responsive Design

The website supports keyboard navigation and responsive layouts across mobile, tablet, and desktop screen sizes.

The Battleship game uses accessible cell labels, keyboard-accessible buttons, visual symbols, and color indicators to distinguish different board states. Game status messages provide feedback for player turns, successful shots, and game completion.

The Battleship lobby and game room achieved Lighthouse Accessibility scores of 100 during local testing. Production Lighthouse testing also achieved scores of 100 in Performance, Accessibility, Best Practices, and SEO on the tested pages.

## Extra Credit

Automatic polling is implemented in the Battleship game room. The game state is refreshed every 15 seconds without requiring a full browser page reload. Polling stops when the game is completed.

## Author

Jiali Sheng

CS5610 — Web Development, Fall 2026
