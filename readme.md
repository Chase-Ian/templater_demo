# local demo portion of LMS and basically demo for Certification System but local only

---

## 🏗️ System Architecture

- **Frontend:** Vue 3 + Vite (Student Interface & Certificate Generation)
- **Backend:** NestJS (Secure Quiz Validation & Scoring Logic)
- **PDF Engine:** `html2canvas` & `jsPDF` (High-fidelity A4 Landscape)
- **Security:** Server-side score calculation to prevent Client-Side tampering.

---

## 🛠️ Installation & Local Setup

### 1. Prerequisites
- **Node.js** (v18.x or higher)
- **npm** (v9.x or higher)

### 2. Repository Structure
```text
.
├── frontend/        # Vue 3 Student Portal
└── backend/         # NestJS Validation API

3. testing both locally and codespaces
Bash
# Navigate to my-certificate-app folder
cd my-certificate-app

# Install dependencies(skip if already installed)
npm install 

# Start the development server (Defaults to Port 3000)
npm run dev

📋 Prerequisites & Initial Installation for local testing
Before testing locally, you must ensure your environment is prepared with the following global tools and project-specific libraries.

System Requirements
Node.js: Download & Install Node.js (Use the LTS version).
https://nodejs.org/en 

Terminal: Use PowerShell, CMD, or Bash.
