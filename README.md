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

### Deployment settings

- **Vercel frontend** uses the `frontend` Root Directory. Its configuration builds with `npm run build`, serves `build`, and supports direct links such as `/signup`.
- **Netlify frontend** uses the repository's root `netlify.toml`. It builds from `frontend` and publishes `frontend/build`. The frontend's `public/_redirects` handles direct links.
- **Render API** uses the `backend` Root Directory, `npm ci` as the build command, `npm start` as the start command, and `/health` as the health check path. The health endpoint returns 200 when MongoDB is connected and 503 otherwise.
