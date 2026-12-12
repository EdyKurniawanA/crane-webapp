# Crane Operational Monitoring Web App (`crane-webapp`)

A full-stack **Next.js 14 + TypeScript + Firebase** operational monitoring web application designed for authenticated real-time crane/equipment status monitoring, operator profiles, and cloud deployment.

> **Portfolio & Case Studies:** [edykurniawana.github.io](https://edykurniawana.github.io/) • **Live Demo Videos:** [Google Drive Folder](https://drive.google.com/drive/folders/1rzKm4k0L8A__tDU5rAIHdulptDyov9iU)

## Key Features
- **Real-Time Firebase Telemetry (`/monitor`):** Live synchronization with **Firebase Realtime Database** displaying Load Cell weight, Temperature gauges (°C/°F), Humidity live chart, Vibration frequency/count, and an interactive **3D HC-SR04 X/Y/Z spatial position grid**.
- **Authentication & User Profiles (`/login`, `/profile`):** Integrated with **Firebase** for secure user sign-in, session context management, and profile data.
- **Theme Support & Clean UX:** Supports light/dark theming (`next-themes`) with modular React contexts and custom hooks.
- **Cloud-Ready Deployment:** Preconfigured with Firebase Hosting / App Hosting (`firebase.json`, `apphosting.yaml`) and a one-command build/deploy script.

<!-- Optional: Add a screenshot of your /monitor dashboard at public/crane-dashboard.png and uncomment below -->
<!-- ![Crane Monitoring Dashboard](public/crane-dashboard.png) -->

## Tech Stack
- **Frontend:** Next.js 14.2 (App Router), React 18, TypeScript 5
- **UI & Animation:** Tailwind CSS, Radix UI, Framer Motion, Lucide Icons, `next-themes`
- **Backend & Hosting:** Firebase v10 (Auth, Database, Firebase Hosting)

## Project Routes
- `/` — Landing & system overview
- `/monitor` — Live operational monitoring dashboard
- `/login` — Operator authentication
- `/profile` — User account & profile settings
- `/about` & `/contact` — Project documentation and support routes

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Configure Firebase environment variables in .env.local
# NEXT_PUBLIC_FIREBASE_API_KEY=...
# NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=...
# NEXT_PUBLIC_FIREBASE_PROJECT_ID=...

# 3. Start local dev server
npm run dev

# 4. Build & deploy to Firebase
npm run deploy
```

---

### Author
**Edy Kurniawan Aksan** — Electrical Engineering | Computer Vision, Python Automation & Web Monitoring  
Portfolio: [edykurniawana.github.io](https://edykurniawana.github.io/) • LinkedIn: [edy-kurniawan-a-](https://www.linkedin.com/in/edy-kurniawan-a-/)
