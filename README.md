# 🏥 OmniPortal - Your All-in-One Health Companion

A modern, feature-rich health and wellness portal built with **React**, **TypeScript**, **Vite**, and **Tailwind CSS**. Powered by **Google Gemini AI** for intelligent health insights.

## ✨ Features

- 🏠 **Landing Page** – Beautiful hero section with smooth animations
- 📊 **Dashboard** – Personalized health overview with real-time clock and health score
- 🗺️ **Hospital Locator** – Find nearby hospitals on an interactive Leaflet map
- 💊 **Pharmacy** – Track prescriptions and medication schedules
- 🩺 **Health Hub** – AI-powered health advice and medical cost estimator
- 📈 **Health Tracker** – Monitor blood glucose, blood pressure, and body conditions
- 📰 **Health News** – Latest medical breakthroughs via AI-powered search
- 🎮 **Stress Relief** – Breathing exercises and bubble pop mini-games
- 👩‍⚕️ **Women's Health** – PCOD/PCOS guidance and lifestyle solutions
- 🏨 **Medical Services** – Book appointments with hospitals and doctors
- 🛡️ **Admin Panel** – Administrative dashboard with health metrics
- 🔐 **Login/Signup** – Authentication system with role-based access

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- npm (comes with Node.js)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ShivamanimonsterKing/health.git
   cd health
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **(Optional) Set up Gemini AI:**
   - Copy `.env.example` to `.env`
   - Add your [Gemini API Key](https://aistudio.google.com/app/apikey)
   ```bash
   cp .env.example .env
   ```
   > The app works without a Gemini API key — AI features will use demo/fallback data.

4. **Run the frontend:**
   ```bash
   npm run dev
   ```

5. **Open in browser:**
   ```
   http://localhost:3000
   ```

### Running the Backend (Optional)

The backend provides a health-check and config API:
```bash
npm run server
```
Backend runs on `http://localhost:3001`

## 🔑 Demo Login

| Role    | Email                  | Password   |
|---------|------------------------|------------|
| Admin   | admin@medjestic.com    | admin123   |
| Patient | any email              | any password |

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| React 19 | UI Framework |
| TypeScript | Type Safety |
| Vite 6 | Build Tool & Dev Server |
| Tailwind CSS 4 | Styling |
| React Router 7 | Routing |
| Framer Motion | Animations |
| Recharts | Charts & Graphs |
| Leaflet | Interactive Maps |
| Google Gemini AI | AI-powered Health Insights |
| Express.js | Backend API Server |

## 📁 Project Structure

```
├── index.html          # Entry HTML
├── package.json        # Dependencies & scripts
├── vite.config.ts      # Vite configuration
├── tsconfig.json       # TypeScript configuration
├── server.js           # Express backend server
├── .env.example        # Environment variables template
└── src/
    ├── main.tsx        # React entry point
    ├── App.tsx         # Root component with routing
    ├── index.css       # Global styles
    ├── types.ts        # TypeScript interfaces
    ├── pages/          # Page components
    │   ├── Landing.tsx
    │   ├── Dashboard.tsx
    │   ├── Explore.tsx
    │   ├── HealthHub.tsx
    │   ├── HealthTracker.tsx
    │   ├── HealthNews.tsx
    │   ├── WomenHealth.tsx
    │   ├── Pharmacy.tsx
    │   ├── Appointments.tsx
    │   ├── Games.tsx
    │   ├── Admin.tsx
    │   ├── Login.tsx
    │   ├── FAQ.tsx
    │   ├── PrivacyPolicy.tsx
    │   ├── InsurancePolicy.tsx
    │   ├── FollowUs.tsx
    │   └── ContactUs.tsx
    ├── services/
    │   └── geminiService.ts  # Gemini AI integration
    └── utils/
        └── cn.ts       # Tailwind class merging utility
```

## 📜 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite dev server on port 3000 |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run server` | Start Express backend |
| `npm run lint` | Run TypeScript type checking |

## 📄 License

This project is private and for personal/educational use.

---

Made with ❤️ by **Shivamani**
