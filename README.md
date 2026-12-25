# Maharashtra Heritage Explorer

A full-stack web application for discovering historic forts, temples, monuments, and natural heritage sites across districts of Maharashtra.

## Project Structure

```text
heritage.explorer/
├── package.json              # Root scripts (dev, build, lint, start)
├── client/                   # React + Vite frontend
│   ├── index.html
│   ├── vite.config.js        # Dev proxy (/api -> http://localhost:5000)
│   ├── eslint.config.js
│   ├── public/
│   │   ├── favicon.svg
│   │   └── images/           # Local district & heritage site images (.jpg)
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── api/client.js     # Centralized API request helper
│       ├── components/Navbar.jsx
│       ├── context/
│       │   ├── authContext.js
│       │   └── AuthProvider.jsx
│       ├── pages/
│       │   ├── Dashboard.jsx
│       │   ├── Login.jsx
│       │   ├── PlaceDetail.jsx
│       │   ├── PlacesList.jsx
│       │   └── Register.jsx
│       └── styles/index.css
└── server/                   # Express backend API
    ├── data/
    │   ├── districts.json
    │   ├── places.json
    │   └── users.json
    └── src/
        ├── index.js          # App entry point & middleware
        ├── routes/
        │   ├── auth.js       # /api/auth/register, /api/auth/login
        │   ├── districts.js  # /api/districts
        │   └── places.js     # /api/places, /api/places/:id
        └── utils/
            └── fileStore.js  # JSON file storage helpers
```

## Getting Started

Install dependencies (if not already installed):

```bash
npm install
npm --prefix server install
npm --prefix client install
```

Run both frontend and backend in development mode:

```bash
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:5000` (health check: `/api/health`)

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Express server and Vite dev server concurrently |
| `npm run server` | Start only the Express backend |
| `npm run client` | Start only the Vite frontend |
| `npm run build` | Build the frontend for production into `client/dist` |
| `npm run lint` | Run ESLint on the frontend |
| `npm start` | Start the backend server (`server/src/index.js`) |

## Environment Variables (Optional)

- `PORT` — Backend server port (default: `5000`)
- `JWT_SECRET` — Secret key for signing JWT tokens
- `VITE_API_URL` — Custom API base URL for the frontend (default: `/api`)
