# 🌉 KARMA-SETU (कर्म सेतु)
### India's AI-Powered Hyperlocal Recruitment Platform

> **Karma-Setu** (*The Bridge to Work*) is a unified recruitment platform designed to connect daily-wage workers, skilled tradespeople, and local businesses across India. Transparent, fair, and accessible — with zero worker recruitment fees.

---

## 🚀 Key Highlights

- **🤖 AI-Powered Matchmaking:** Intelligent matching engine factoring in skills, distance, expected wages, and urgency.
- **📍 Hyperlocal Discovery:** Radius-based job and worker discovery with interactive radar map visualization.
- **🗣️ Multilingual & Voice Ready:** Native support for English, Hindi (हिन्दी), Telugu (తెలుగు), Kannada (ಕನ್ನಡ), Tamil (தமிழ்), and Marathi (मराठी), along with voice search capabilities.
- **⚡ Urgent & Daily Wage Hiring:** Fast-track hiring for emergency needs (construction helpers, electricians, plumbers, delivery riders, AC technicians).
- **📋 End-to-End Application Tracking:** 8-stage transparent pipeline from *Applied* to *Joined* and *Completed*.
- **📊 Daily Attendance & Wage Tracker:** In-app worker management register with one-click wage disbursement logging.
- **🛡️ Fraud Prevention & Moderation:** Automated flags for suspicious upfront-fee listings and wage non-payment complaints.

---

## 👥 User Roles & Dashboards

| Role | Capabilities | Demo Account |
| :--- | :--- | :--- |
| **Worker (👷)** | Discover matched jobs, view AI fit explanations, track applications, chat with employers, generate AI resumes. | `worker@demo.com` / `worker123` |
| **Employer (🏢)** | Post jobs via natural language AI prompt, discover nearby candidates, manage applicant pipeline, track daily attendance & wages. | `employer@demo.com` / `employer123` |
| **Admin (🛡️)** | Monitor platform analytics, review flagged / scam listings, resolve worker-employer disputes. | `admin@demo.com` / `admin123` |

---

## 🛠️ Tech Stack & Architecture

- **Frontend:** Pure HTML5, Modern CSS3 (CSS Custom Properties, Flexbox, Grid, Dark Mode toggle), Vanilla ES6 JavaScript.
- **Zero Build Dependencies:** Single-page application architecture that runs directly in any modern browser without npm/webpack/bundlers.
- **State Management:** Reactive local state persisted via browser `localStorage`.
- **Speech Integration:** Web Speech API (`webkitSpeechRecognition`) for voice-based search.

---

## 🚦 Getting Started

### Run Locally
Simply clone this repository and open `index.html` in your browser:
```bash
git clone https://github.com/aniketpatil007-spoiler/KARMA-SETU.git
cd KARMA-SETU
# Open index.html in any browser (or double click the file)
```

### GitHub Pages Deployment
1. Go to **Settings** > **Pages** in this GitHub repository.
2. Under **Build and deployment**, select `Deploy from a branch`.
3. Choose branch `main` and folder `/ (root)`.
4. Click **Save** — your live website will be accessible globally in minutes!

---

## 🗺️ Production Roadmap

- [ ] Connect **Supabase** / **PostgreSQL** for backend authentication, persistent databases, and Row-Level Security (RLS).
- [ ] Integrate **Google Maps JavaScript API** for real-world GPS geocoding and live route distance tracking.
- [ ] Connect Gemini via **Google GenAI SDK** for advanced conversational assistance and dialect speech recognition.
- [ ] Integrate **UPI / Razorpay** for digital wage escrow and employer subscription billing.

---

## 📄 License
MIT License. Built for empowerment and fair labor recruitment across India.
