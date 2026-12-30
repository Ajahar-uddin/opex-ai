# PPT AI

Turn a prompt into a slide deck you can edit, present in the browser or download as a PowerPoint file.

**Live demo:** https://opex-ai.vercel.app (sign in with Google or GitHub)

## Features

- Generate a deck from a prompt, or start from a template
- Choose the style (minimal, professional, creative, bold), tone (formal, casual, persuasive, informative) and layout (text-heavy, visual, balanced, bullet points)
- Speaker notes and an image for each slide
- Edit, regenerate or delete a presentation
- Slideshow mode with autoplay and keyboard controls
- Export to `.pptx`

## How it works

1. The app saves the presentation and sends an event to Inngest.
2. An Inngest background function marks it as generating and asks Gemini (`gemini-2.5-flash`) for the slides. A Zod schema fixes the shape of the response: title, content, notes and image prompt.
3. The function replaces any old slides with the new ones and marks the presentation as completed. A failed step is retried up to two times.
4. Slide images are generated through ImageKit from each image prompt.

Generation runs in the background, so a slow AI response doesn't hold up the web request.

## Tech stack

- TanStack Start, React 19, TypeScript, Vite
- Tailwind CSS 4, shadcn/ui
- Prisma 7, PostgreSQL
- Better Auth (Google and GitHub sign-in)
- Vercel AI SDK with Google Gemini, Zod
- Inngest, ImageKit, PptxGenJS, Swiper

## Run it locally

You need Node.js, a PostgreSQL database, and accounts for the services below.

```bash
git clone https://github.com/Ajahar-uddin/opex-ai.git
cd opex-ai
npm install
```

Create a `.env` file:

```env
DATABASE_URL=
BETTER_AUTH_URL=http://localhost:3001
BETTER_AUTH_SECRET=

GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

GOOGLE_GENERATIVE_AI_API_KEY=
IMAGEKIT_BASE_URL=

# Use the local Inngest dev server
INNGEST_DEV=1
```

For local sign-in, set the OAuth callback URLs to:

- `http://localhost:3001/api/auth/callback/google`
- `http://localhost:3001/api/auth/callback/github`

Set up the database and start the app:

```bash
npx prisma migrate deploy --config prisma7.config.ts
npm run dev
```

In a second terminal, start the Inngest dev server. Slides aren't generated without it:

```bash
npx inngest-cli@latest dev -u http://localhost:3001/api/inngest
```

Open http://localhost:3001.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server on port 3001 |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |
| `npm run format` | Format with Prettier and fix lint issues |
