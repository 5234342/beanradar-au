# BeanRadar

A personal career platform — profiles and work experience records in one connected workflow, with the underlying facts kept consistent.

Built with Next.js and Supabase. This is a personal project, actively built and tested.

## What it does

- User profiles with Supabase Auth (server/client and SSR authentication, protected pages)
- Work experience records — create, read, update, delete
- Row Level Security (RLS) policies so records are protected per user
- PostgreSQL relational data model

## In development

- Job and application workflows
- Candidate matching
- Resume and cover letter generation
- Manual review and Fact Guard concepts for factual consistency

## Tech stack

- Next.js / React / TypeScript
- Supabase (PostgreSQL, Auth, Row Level Security)

## Status

The hosted demo database is currently paused, so the live demo may be unavailable. The code runs locally with your own Supabase project.

## Run locally

```bash
npm install
npm run dev
```

Create a `.env.local` file in the project root with your Supabase credentials:

```
NEXT_PUBLIC_SUPABASE_URL=your-supabase-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Open http://localhost:3000.

## Author

Fanke Yu — Master of IT student at UTS, based in Wollongong, Australia.
Portfolio: https://fanke-yu.vercel.app
