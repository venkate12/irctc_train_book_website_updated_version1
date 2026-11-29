# QuickTatkal – AI-Powered Indian Railway Ticket Booking Assistant

**QuickTatkal** is a full-stack **React + Node.js + SQLite** web application that guides users step-by-step through preparing Indian Railway ticket bookings (both **Normal** and **Tatkal**), looking up train schedules & availability, reviewing every detail, and handing off securely to the official **IRCTC** website (`https://www.irctc.co.in/nget/train-search`).

> **Security & Compliance Guarantee:**
> - **Never bypasses** IRCTC login, CAPTCHA, OTP, or security restrictions.
> - **Never stores** passwords, OTPs, CVVs, card numbers, or payment credentials (enforced by server-side validation middleware).
> - Users always review & confirm details and complete payment securely on the official IRCTC platform.

---

## Features & Guided Flow

1. **Step 1 — Passenger Details First**
   - Collects **Name**, **Age**, **Gender**, **Mobile Number**, plus optional **Berth Preference** and **Email**.
   - Lets travelers save & reuse non-sensitive passenger preferences in the SQLite database.
2. **Step 2 — Journey Details & Normal / Tatkal Selection**
   - Collects **Source Station**, **Destination Station**, **Journey Date**, and **Travel Class** (`Sleeper`, `3AC`, `2AC`, `1AC`, `CC`, `2S`).
   - Lets users choose **Normal** (60-day Advance Reservation Period) or **Tatkal** (live IST countdown to **10:00 AM IST** for AC / **11:00 AM IST** for Non-AC, 1 day prior).
3. **Step 3 — Available Trains, Timings & Availability**
   - Queries `/api/trains/search` to display matching trains, departure/arrival times, duration, running days, and class availability.
   - **Authorized Data Source Adapter:** Supports plugging in an authorized Railway/IRCTC partner API via `.env` (`RAIL_API_URL`, `RAIL_API_HOST`, `RAIL_API_KEY`). When no external API key is configured, it runs in a clearly labeled **Reference Schedule Mode (Demo Data)** and prompts users to verify live inventory on IRCTC.
4. **Step 4 — Review & Confirm**
   - Full summary with inline passenger editing and mandatory confirmation checkbox before saving to SQLite.
5. **Step 5 — Official IRCTC Handoff & AI Booking Guide**
   - Dedicated button to open `https://www.irctc.co.in/nget/train-search` in a new tab while keeping copy-ready passenger/journey details open.
   - Contextual **QuickTatkal AI Guide** (`POST /api/ai/guide`) supporting optional `GEMINI_API_KEY` or built-in deterministic guidance.
6. **My Bookings Dashboard**
   - View, edit, delete, copy summaries, and manually track booking status/PNR after completing booking on IRCTC.

---

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS v4, Lucide React
- **Backend:** Node.js (Express 5), built-in `node:sqlite` (`DatabaseSync`)
- **AI Agent:** Contextual AI Guide (`server/services/aiAgent.js`) with optional Gemini API integration
- **Tests:** Vitest (unit + full Express/SQLite integration tests)

---

## Running Locally

### Prerequisites
- **Node.js** v22.5+ (tested on Node v26) and **npm**.

### Steps

1. **Install dependencies:**
   ```bash
   npm install
   ```
   *(On Windows PowerShell if `.ps1` scripts are blocked, use `npm.cmd install`, `npm.cmd run dev`, `npm.cmd test`, and `npm.cmd run build`.)*

2. **Optional environment configuration:**
   Copy `.env.example` to `.env` if you want to connect an authorized railway API key or Gemini API key:
   ```bash
   cp .env.example .env
   ```
   Without a `.env` file, the app runs out-of-the-box using local SQLite (`./data/quicktatkal.db`), the built-in AI Guide, and Reference Schedule Mode.

3. **Start both frontend and backend servers:**
   ```bash
   npm run dev
   ```
   - Frontend: `http://localhost:5173`
   - Backend API: `http://localhost:4000` (proxied automatically from `/api`)

4. **Run all tests (rules + backend API + security guardrails):**
   ```bash
   npm test
   ```

5. **Build for production:**
   ```bash
   npm run build
   npm start
   ```
   In production mode (`npm start`), the Express server serves both `/api/*` and the built React `dist/` bundle on port `4000`.

---

## Deployment Guide

### Option 1: Single Full-Stack Service (Render / Railway / Fly.io)
1. Push the repository to GitHub.
2. Create a new **Web Service** on **Render** or **Railway**:
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
   - **Environment Variables:** `PORT=4000`, `DB_PATH=/data/quicktatkal.db` (attach a persistent volume for SQLite), plus optional `RAIL_API_URL`, `RAIL_API_KEY`, `GEMINI_API_KEY`.

### Option 2: Split Frontend (Vercel / Netlify) + Backend (Render / Railway)
1. Deploy the Express backend (`server/index.js`) on Render or Railway and note its HTTPS URL (e.g. `https://quicktatkal-api.onrender.com`).
2. Deploy the Vite React frontend on **Vercel** or **Netlify**:
   - **Build Command:** `npm run build`
   - **Publish / Output Directory:** `d
   - ist`
   - **Environment Variable:** `VITE_API_BASE_URL=https://quicktatkal-api.onrender.com`


### the website link is :
https://irctcbookingtrain.netlify.app







