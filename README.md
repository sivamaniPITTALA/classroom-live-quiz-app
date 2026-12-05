# Classroom Live Quiz App

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

A real-time classroom and faculty live quiz platform built with **React 19, TypeScript, Express, Firebase, and Google Gemini AI**. Instructors can generate quizzes from uploaded documents, launch PIN/QR-protected live rooms, integrate with Google Classroom, and export PDF score analytics—with offline fallback support for students.

---

## Architecture

```mermaid
flowchart LR
    DOC["Uploaded Study Document"] --> AI["Google Gemini AI (@google/genai)"]
    AI --> FAC["Faculty Dashboard & Quiz Editor"]
    GC["Google Classroom Sync"] --> FAC
    FAC --> SRV["Express + Vite Server (server.ts)"]
    SRV <--> FB["Firebase Realtime / Auth"]
    SRV <--> PRES["Presenter Live View (QR + PIN + Timer)"]
    FB <--> STU["Student Live View / Offline Runner"]
    PRES --> ANALYTICS["Results Analytics & PDF Export (jsPDF)"]
```

---

## Key Features

- **Live Classroom Rooms:** Instant room PIN generation (`generateRoomPin`) and QR-code join flow (`qrcode`).
- **Faculty & Presenter Controls:** `FacultyDashboard`, `QuizEditor`, `PresenterLiveView`, and `CircularCountdownTimer` for synchronized rounds.
- **AI Quiz Generation:** Upload course documents (`DocumentUploadModal`) to generate quiz questions via `@google/genai`.
- **Google Classroom & TA Access:** `GoogleClassroomModal` integration and `TeachingAssistantAuthModal` support.
- **Offline Runner & Analytics:** `OfflineQuizRunner` fallback, `FinalResultsAnalytics` leaderboard, and automated PDF reports (`pdfReportGenerator.ts` with `jspdf` + `jspdf-autotable`).

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS v4, `motion`, `lucide-react`, `canvas-confetti`
- **Backend & AI:** Node.js, Express (`server.ts`), `@google/genai`, `tsx` / `esbuild`
- **Data & Export:** Firebase, `qrcode`, `jspdf`, `jspdf-autotable`

---

## Getting Started

### 1. Clone & install dependencies

```bash
git clone https://github.com/sivamaniPITTALA/classroom-live-quiz-app.git
cd classroom-live-quiz-app
npm install        # or: bun install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your credentials:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Configure Firebase settings in `firebase-applet-config.json` for your project.

### 3. Run in development or production

```bash
# Development server (Express + Vite middleware on port 3000)
npm run dev

# Type-check
npm run lint

# Production build & start
npm run build
npm start
```

---

## Project Structure

```text
classroom-live-quiz-app/
├── src/
│   ├── components/         # FacultyDashboard, PresenterLiveView, StudentLiveView, QuizEditor, etc.
│   ├── data/               # Sample quizzes and TA data
│   ├── utils/              # audio, classroomService, pdfReportGenerator, storage
│   ├── App.tsx
│   └── main.tsx
├── server.ts               # Express + Gemini AI + Vite server
├── firebase-applet-config.json
├── .env.example
├── package.json
└── vite.config.ts
```

---

## License

This project is licensed under the [MIT License](./LICENSE).
