# Personal Portfolio (Full-Stack)

A full-stack personal portfolio combining a **React 19 + Three.js** frontend (deployed on **Vercel**) with a **Django REST API** backend in `server/` (prepared for Postgres and **Render**).

<p>
  <a href="https://personal-portfolio-arnold-19.vercel.app">
    <img src="https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white" alt="Tailwind CSS v4" />
  <img src="https://img.shields.io/badge/Three.js-0.184-000000?style=flat-square&logo=three.js&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Django-REST%20API-092E20?style=flat-square&logo=django&logoColor=white" alt="Django REST API" />
</p>

**Live Site:** [personal-portfolio-arnold-19.vercel.app](https://personal-portfolio-arnold-19.vercel.app)

---

## Features

- **Interactive 3D Backdrop:** Real-time WebGL background rendered with Three.js (`src/components/ThreeBackdrop.jsx`).
- **Modern Responsive UI:** Built with React 19, Vite 8, and Tailwind CSS v4.
- **Contact Form API:** Django REST backend (`server/`) configured for PostgreSQL persistence.
- **Cloud-Ready Deployment:** Includes `vercel.json` for the frontend and `render.yaml`, `server/Dockerfile`, and `server/Procfile` for the backend.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React 19, Vite 8, Tailwind CSS v4, Three.js |
| Backend | Django REST API (`server/`), PostgreSQL |
| Linting | ESLint 10 |
| Deployment | Vercel (frontend) & Render (backend) |

---

## Project Structure

```text
Personal_Portfolio/
├── public/
├── server/                     # Django REST API backend
│   ├── api/                    # API endpoints & models
│   ├── server_project/         # Django project settings
│   ├── Dockerfile              # Container build for deployment
│   ├── Procfile                # Process entry point
│   ├── .env.example            # Backend environment variable template
│   ├── manage.py
│   ├── requirements.txt
│   └── README.md               # Backend-specific setup instructions
├── src/
│   ├── components/
│   │   └── ThreeBackdrop.jsx   # Three.js animated backdrop
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── render.yaml                 # Render Blueprint config
├── vercel.json                 # Vercel frontend deployment config
├── vite.config.js
└── package.json
```

---

## Local Development

### 1. Frontend

```bash
git clone https://github.com/KuroiAkuma19/Personal_Portfolio.git
cd Personal_Portfolio

npm install
npm run dev
```

Available frontend scripts:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the repository |

### 2. Backend (`server/`)

See [`server/README.md`](server/README.md) for setting up the Python virtual environment, installing `server/requirements.txt`, configuring `.env` from `server/.env.example`, and running the Django server.

---

## Deployment

### Frontend (Vercel)
1. Import this repository into [Vercel](https://vercel.com/). `vercel.json` configures the static build automatically.
2. Add the environment variable:
   ```env
   VITE_API_BASE=https://<your-backend-service>.onrender.com
   ```
   This connects the contact form to your deployed Django API.

### Backend (Render)
1. Deploy `server/` on [Render](https://render.com/) (or Railway/Fly.io) using the included `render.yaml`, `server/Dockerfile`, or the build/start commands in `server/README.md`.
2. Configure PostgreSQL and environment variables based on `server/.env.example`.

---

## Author

**Arnold Wilson Fernandes** ([@KuroiAkuma19](https://github.com/KuroiAkuma19))  
[LinkedIn](https://www.linkedin.com/in/arnoldfernandes1945) · [Email](mailto:arnoldfern.1945@gmail.com)
