<div align="center">

<h1>🎙️ Voicy</h1>

<p>An open-source AI-powered Text-to-Speech and zero-shot voice cloning SaaS platform.</p>

<p>
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#getting-started">Getting Started</a>
</p>

</div>

## 📌 About

**Voicy** is a fully functional web application that enables users to generate high-quality speech from text and perform zero-shot voice cloning. It is built as a multi-tenant B2B platform with team workspaces and usage-based metered billing.

## 🚀 Features

- **Text-to-Speech Generation:** Generate high-fidelity speech from text with adjustable parameters for creativity, expression, and pacing.
- **Zero-Shot Voice Cloning:** Clone any voice instantly using just a short 10-second reference audio sample.
- **Interactive Audio Player:** Responsive, waveform-based audio player with seek, playback controls, and downloadable history.
- **Multi-Tenant Architecture:** Secure team workspaces managed automatically via Clerk organizations.
- **Usage-Based Billing:** Pay-as-you-go architecture using Polar APIs to accurately track and bill character generations.

## 💻 Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, Tailwind CSS, shadcn/ui
- **Backend:** Node.js, tRPC, Prisma ORM
- **Database & Storage:** PostgreSQL, Cloudflare R2
- **AI/ML Infrastructure:** Chatterbox TTS deployed on serverless GPU containers (Modal)
- **Third-party Services:** Sentry (Monitoring), Clerk (Auth), Polar (Billing)

## 🛠️ Getting Started

### Prerequisites

- Node.js 20+
- PostgreSQL Database server
- Cloudflare R2 bucket
- Modal account (for serverless GPU execution)
- Clerk & Polar accounts

### Installation & Setup

1. **Clone the repository:**
   `ash
   git clone https://github.com/AKV-7/Voicy.git
   cd Voicy
   `

2. **Install dependencies:**
   `ash
   npm install
   `

3. **Environment Variables:**
   Copy the .env.example file to .env and fill in your configuration:
   `ash
   cp .env.example .env
   `

4. **Initialize Database:**
   `ash
   npx prisma migrate dev
   npx prisma db seed
   `

5. **Run the Development Server:**
   `ash
   npm run dev
   `
   Open http://localhost:3000 to view the application!

## 📄 License

This project is open-source and available under the standard MIT License.
