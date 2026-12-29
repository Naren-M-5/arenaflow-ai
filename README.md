# ArenaFlow AI

`React`  `Firebase`  `Gemini`  `Tailwind CSS`

**Which gate should a fan use when the nearest entrance is crowded?** ArenaFlow shows the same simulated venue from two viewpoints.

| [Fan view](src/pages/FanMode.jsx) | [Staff view](src/pages/StaffMode.jsx) |
| --- | --- |
| Compare gate queues and ask for directions | Inspect crowd density on a venue heatmap |
| Use voice prompts or increase the interface scale | Identify busy zones and review suggested actions |

## Follow the demo

Open both views and compare a gate on the map with its queue card. The simulator writes updates to Firebase every eight seconds when connected. These are demonstration readings.

## Setup Instructions

Use a dedicated Firebase test project with Realtime Database enabled. Register a web app and copy its configuration. Restrict access to the demo data. Keep public reads and writes disabled.

### Environment Variables
Copy `.env.example` to `.env` and fill in your keys:
```env
VITE_GEMINI_API_KEY=your_gemini_key

VITE_FIREBASE_API_KEY=your_firebase_key
VITE_FIREBASE_AUTH_DOMAIN=your_firebase_domain
VITE_FIREBASE_DATABASE_URL=your_firebase_db_url
VITE_FIREBASE_PROJECT_ID=your_firebase_project
VITE_FIREBASE_STORAGE_BUCKET=your_firebase_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_sender
VITE_FIREBASE_APP_ID=your_firebase_app_id
```

### Running Locally
```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Vite exposes `VITE_` values to the browser. Route Gemini calls through a server before publishing a build with a private key.
