# Study Planner - AI Powered

A full-stack application to help students plan their exam preparation with AI-generated study schedules and topic explanations.

## 📋 Project Overview
- **Problem:** Students struggle to plan study schedules and get concept clarification
- **Solution:** AI-powered study planner with weekly schedules, topic explanations, and progress tracking

## 🛠 Tech Stack
- **Frontend:** Next.js 15, TypeScript, Tailwind CSS
- **Backend:** FastAPI (Python)
- **Database:** PostgreSQL (via Supabase/Neon) + Prisma ORM
- **AI:** OpenAI API (GPT-4o-mini)
- **Deployment:** Vercel + Railway

## ✨ Features (MVP)
- Create subjects with exam dates and weekly study hours
- Add topics per subject
- AI generates weekly study plan (JSON) fitting all topics before exam
- "Explain topic" → AI returns clear explanation + practice question
- Mark topics Done/In Progress with confidence (1–5)
- Progress analytics: completion %, weak topics, weekly breakdown

## 🚀 Getting Started

### Prerequisites
- Node.js v20+
- Python v3.11+
- OpenAI API key
- PostgreSQL database

### Local Setup
1. Clone the repo:
   ```bash
   git clone https://github.com/kadambaritilekar/study-planner.git
