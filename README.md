# SatStock 📈

SatStock is a full-stack stock trading simulation platform inspired by Zerodha.
It allows users to view market data, manage holdings, and place buy/sell orders
in a simulated trading environment.

This project is built for learning full-stack development using the MERN stack.

---
link - https://satstock-xo91.vercel.app/
link  holdinng - https://satstock-gamma.vercel.app/
## 🚀 Tech Stack

### Frontend
- React.js
- CSS
- Axios

### Dashboard (Trading App)
- React.js
- Context API
- Charts & UI components

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

---

## 📂 Project Structure

## 🔧 Environment Setup

For local development, copy `frontend/.env.example` to `frontend/.env`. Set `REACT_APP_API_URL=http://localhost:5000` to use a local backend, or leave the example value to use Render:

```
cp frontend/.env.example frontend/.env
```

On Vercel, set `REACT_APP_API_URL=https://satstock.onrender.com` for the frontend and redeploy after changing the variable. On Render, set `MONGODB_URI` and, if you use a custom frontend domain or preview, set `CORS_ORIGIN` to the comma-separated list of exact frontend origins that need access (including any default origins you still use). Origins omit the trailing slash.
