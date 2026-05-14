# VitaMatch - Health-First Dating Application

**A relationship platform where compatibility is grounded in lifestyle alignment, emotional readiness, and intentional pacing.**

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ and npm/yarn
- Supabase account (free tier available at supabase.com)

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/kaiserx-debug/date-app.git
   cd date-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env.local
   ```

4. **Add Supabase credentials to `.env.local`**
   - Go to supabase.com and create a new project
   - Copy your project URL and anon key
   - Update `.env.local` with these values

5. **Set up the database**
   - Go to your Supabase project SQL editor
   - Copy and paste the contents of `supabase/migrations/0001_init_schema.sql`
   - Run the SQL to create all tables

6. **Start the development server**
   ```bash
   npm run dev
   ```

7. **Open your browser**
   - Navigate to `http://localhost:3000`

## 📋 Features Included

- ✅ User authentication with email/password
- ✅ Multi-step onboarding (profile, goals, lifestyle, values)
- ✅ Manual profile browsing
- ✅ Like/Pass matching system
- ✅ Real-time messaging between matches
- ✅ 5-stage progression system
- ✅ Privacy-first consent tracking
- ✅ GDPR/HIPAA compliance ready
- ✅ Tailwind CSS styling
- ✅ TypeScript type safety
- ✅ Form validation with Zod

## 🗂️ Project Structure

```
date-app/
├── src/
│   ├── app/                    # Next.js pages
│   │   ├── auth/               # Auth pages (login, signup)
│   │   ├── onboarding/         # 4-step profile setup
│   │   ├── browse/             # Profile browsing
│   │   ├── chat/[id]/          # Messaging interface
│   │   ├── match/[id]/         # Match profile view
│   │   ├── layout.tsx          # Root layout
│   │   └── page.tsx            # Home landing page
│   ├── components/             # Reusable components
│   │   └── auth/               # Auth forms
│   ├── lib/
│   │   ├── auth/               # Auth middleware
│   │   ├── supabase/           # Supabase clients
│   │   └── utils/              # Validation & helpers
│   ├── styles/                 # Global styles
│   └── types/                  # TypeScript types
├── supabase/
│   └── migrations/             # Database migrations
├── docs/                       # Documentation
├── package.json                # Dependencies
├── tsconfig.json               # TypeScript config
└── tailwind.config.js          # Tailwind config
```

## 🔧 Available Commands

```bash
npm run dev         # Start development server
npm run build       # Build for production
npm run start       # Start production server
npm run lint        # Run ESLint
npm run type-check  # Check TypeScript types
npm run format      # Format code with Prettier
```

## 🔒 Privacy & Security

- All consent is tracked in the database
- GDPR/HIPAA compliance built-in
- Messages prepared for encryption
- Row-level security (RLS) enforced
- Health data marked as optional
- Soft deletes with 30-day recovery

## 📱 User Flow

1. **Sign Up** → Create account with GDPR/HIPAA consent
2. **Onboarding** → Complete 4-step profile setup
3. **Browse** → View and like profiles
4. **Match** → Get matched with someone who liked you back
5. **Chat** → Start conversation in Stage 1
6. **Progress** → Unlock features as relationship progresses through 5 stages

## 🎯 The 5-Stage System

| Stage | Features | Unlock Condition |
|-------|----------|-----------------|
| 1 | Text chat | Mutual like |
| 2 | Voice notes, wellness data | 3+ days of messaging |
| 3 | Video calls, app-suggested meetings | Both complete connection check-in |
| 4 | Self-arranged meetings | 7+ days consistent chat |
| 5 | Couple features, relationship tools | Both confirm comfort |

## 🐛 Troubleshooting

### "Supabase connection error"
- Verify `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in `.env.local`
- Ensure Supabase project is active

### "Database tables not found"
- Copy entire SQL migration from `supabase/migrations/0001_init_schema.sql`
- Run in Supabase SQL editor

### "Auth not working"
- Ensure Supabase Auth is enabled in project settings
- Check that user exists in Supabase Auth dashboard

## 🤝 Contributing

Contributions welcome! Please follow existing code style and add tests for new features.

## 📄 License

MIT License - see LICENSE file for details

## 🚀 Next Steps

1. Test the app locally
2. Customize theme colors in `tailwind.config.js`
3. Implement AI matching algorithm (Phase 2)
4. Deploy to Vercel or your preferred platform

---

**Questions?** Open an issue or refer to the [PRD documentation](./docs/PRD.md) for more details.
