# LAHacks — happytravels

A web app built at LA Hacks: a React frontend (`frontend/happytravels`) with an Express + MongoDB backend (`backend/`).

## Structure

- `backend/index.js` — Express server (port `8000`) with user signup and other routes backed by MongoDB (`mongodb` driver, `bcrypt`, `uuid`, `cors`)
- `frontend/happytravels/` — Create React App frontend (React Router, React Bootstrap, `react-cookie`)
- `backend/node_modules/` and `node_modules/` are committed to the repo (ignoring them is recommended for future work)

## Running the backend

```bash
cd backend
npm install
npm run start:backend      # nodemon index.js on http://localhost:8000
```

Set your own MongoDB connection string in `backend/index.js` (replace the `<PASSWORD>` placeholder) before running.

## Running the frontend

```bash
cd frontend/happytravels
npm install
npm start                  # http://localhost:3000
```
