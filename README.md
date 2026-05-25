# Train Track

A real-time subway and light rail tracking application for the USA.

## Features

- 🗺️ Interactive map with live train locations
- 🚇 Real-time train tracking across major US transit systems
- 📍 Station information and schedules
- 🎯 Route planning and trip recommendations
- 📱 Responsive design for mobile and desktop

## Supported Transit Systems

- NYC Subway (MTA)
- BART (San Francisco Bay Area)
- CTA (Chicago)
- WMATA (Washington DC)

## Tech Stack

### Frontend
- React 18 with TypeScript
- Vite for bundling
- Axios for API calls

### Backend
- Node.js + Express
- TypeScript
- Mock data (ready for GTFS integration)

## Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

1. Install backend dependencies
```bash
cd server
npm install
```

2. Install frontend dependencies
```bash
cd client
npm install
```

3. Start development servers

Backend:
```bash
cd server
npm run dev
```

Frontend (new terminal):
```bash
cd client
npm run dev
```

4. Open http://localhost:5173 in your browser

## Project Structure

```
train-track/
├── server/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── data/
│   │   └── server.ts
│   └── package.json
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── package.json
└── README.md
```

## API Endpoints

- `GET /api/systems` - Get all transit systems
- `GET /api/trains?system=mta` - Get trains for a system
- `GET /api/trains/:id` - Get specific train
- `GET /api/stations?system=mta` - Get stations for a system
- `GET /api/stations/:id` - Get specific station

## Next Steps

- [ ] Integrate real GTFS data feeds
- [ ] Add WebSocket support for real-time updates
- [ ] Implement Mapbox GL for interactive mapping
- [ ] Add user authentication
- [ ] Build trip planning features
- [ ] Deploy to production

## License

MIT
