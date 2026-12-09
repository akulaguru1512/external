# Personal Expenses Management

## 1. Run Frontend Only (Works Immediately Without Backend)
```bash
cd frontend
npm install
npm run dev
```
Open the URL shown in the terminal (usually `http://localhost:5173`).
When the backend is not running, the frontend automatically saves and loads expenses in `localStorage`.

## 2. Run With MySQL + Node Backend (Optional)
1. Ensure MySQL is running on `127.0.0.1:3306` (update `password` in `backend/server.js` if needed).
2. In a separate terminal:
```bash
cd backend
npm install
npm start
```
The frontend will automatically detect `http://localhost:5000` and switch to MySQL database mode.
