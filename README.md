# TuniShield 🛡️🇹🇳

Platform for Cyber Safety Awareness in Tunisia.
Built with Next.js 14, Tailwind CSS, Prisma, and SQLite.

## Features
- **Modern Cyber UI**: Glassmorphism, animations, dark mode default.
- **Scanner**: QR Code & Link safety analysis.
- **Community**: Report scams and share experiences.
- **Daily Quiz**: Learn cyber safety with interactive daily quizzes.
- **I18n**: Tunisian Arabic & French support.
- **Auth**: Email-only OTP login (no passwords).

## Prerequisites
- Node.js 18+
- npm

## Setup

1. **Install Dependencies**
   ```bash
   npm install
   ```
   *Note: If you encounter issues with `prisma` commands, try running `npx prisma --version` to ensure it is available.*

2. **Database Setup**
   ```bash
   # Generate Prisma Client
   npx prisma generate

   # Push Schema to SQLite DB
   npx prisma db push

   # (Optional) Seed Data
   npx prisma db seed
   ```

3. **Environment Variables**
   Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
   - `DATABASE_URL`: Defaults to local SQLite file.
   - `RESEND_API_KEY`: Add your Key if you want real emails, else check console for OTP codes.
   - `SESSION_SECRET`: Set a secure secret.

4. **Run Development Server**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000).

## Project Structure
- `/app`: Next.js App Router pages & API routes.
- `/components`: Reusable UI components (GlassCard, Button, etc.).
- `/lib`: Utilities (DB, Auth, I18n).
- `/prisma`: Database schema and seed.

## Required Images
- `app/page.tsx`: Uncomment the placeholder at line ~60 and add a screenshot of the dashboard for the landing page preview.

## Security Notes
- OTP codes expire in 10 minutes.
- Rate limiting is implemented on OTP endpoints (basic).
- Sessions are secure HTTP-only cookies.

## Troubleshooting
If you encounter `prisma` or `tailwind` errors:
1. Ensure dependencies are installed: `npm install`
2. Run database setup: `npx prisma db push`
3. Seed data manually if needed: `npx -y tsx prisma/seed.ts`
4. Start dev server: `npm run dev`

Enjoy building a safer digital Tunisia! 🇹🇳
