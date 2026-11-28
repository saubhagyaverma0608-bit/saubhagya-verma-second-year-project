# React + Express API: Connecting Frontend with Backend

**Practical No. 1** | Saubhagya Verma | B.Tech 2nd Year  | Roll No. 25150050015

## Objective
To create a simple web API using Express.js and connect it with a React (Vite) frontend. The frontend sends a GET request to the backend and displays the server response on the webpage.

## Software Required
- Node.js and npm
- Visual Studio Code
- React with Vite
- Express.js
- CORS package
- Web browser

## Project Structure
```
microservices/
├── backend/    # Express server (port 5000)
└── frontend/   # React + Vite app (port 5173)
```

## How to Run

### 1. Start the backend
```
cd backend
npm install
node server.js
```
The server runs at `http://localhost:5000`.
Test the API: `http://localhost:5000/api/message`

### 2. Start the frontend
Open a new terminal:
```
cd frontend
npm install
npm run dev
```
Open `http://localhost:5173` in the browser.

## How It Works
- The backend exposes a `GET /api/message` endpoint that returns a JSON message.
- `cors` is used so the React app (port 5173) can call the API on a different port (5000).
- The React app uses `fetch()` inside `useEffect` to call the API and shows the response on the page.

## Output
The webpage displays the message sent by the Express server.
