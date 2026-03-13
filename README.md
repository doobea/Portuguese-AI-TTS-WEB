# Portuguese-AI-TTS-WEB

An AI-powered Portuguese voice studio built for teaching, dialogue dubbing, and expressive speech production.

This is not just another text-to-speech demo. It is a full workflow product designed for real classroom use: paste Portuguese text, let AI understand the structure, match voices, shape delivery, generate natural speech, and keep editing until the result feels right.

## Why This Project Stands Out

- Built for real Portuguese teaching workflows, not generic TTS experiments
- Combines one-click generation with precise manual control
- Optimized for dialogue-heavy educational content
- Includes user management, admin tools, voice sync, and file governance
- Designed as a complete product, not just a model wrapper

## The Core Experience: V3 MAX

`V3 MAX` is the signature workflow of the platform.

Paste a full Portuguese passage and the system can:
- understand whether it is narration or dialogue
- identify structure and speakers
- match suitable voices automatically
- enrich the text with expressive tags for ElevenLabs V3
- generate a playable, downloadable result in one flow

Then it goes one step further.

After generation, the result remains editable:
- rewrite lines
- switch voices manually
- adjust pauses between sentences
- preview individual lines
- regenerate from your edited script

That combination of speed and control is what makes the experience feel production-ready.

## Traditional Workspace Still Matters

Not every project should be fully automated.

The classic workspace remains available for creators who want hands-on control:
- single-paragraph synthesis
- dialogue stitching
- per-line preview
- multi-speaker manual assignment

This makes the platform useful both for rapid generation and careful studio-style editing.

## Built for Real Operations, Not Just a Demo

The admin side is part of the product:
- integration settings
- user management
- voice management
- generation history
- automatic file cleanup

That means the platform is suitable for sustained use, not just one-off testing.

## Key Features

- login and role-based access control
- admin and standard user system
- user password management
- Portuguese text-to-speech generation
- dialogue stitching and preview
- V3 MAX intelligent generation and editable enhancement workflow
- voice sync, favorites, and filtering
- playback and download for generated files
- scheduled cleanup for generated media

## Tech Stack

### Frontend
- Next.js 16
- React 19
- TypeScript

### Backend
- Fastify
- TypeScript
- Prisma

### Data and Deployment
- SQLite
- PM2
- Nginx

### Model Providers
- ElevenLabs
- Qwen

## Who This Is For

- Portuguese teachers
- educational content teams
- AI dubbing product builders
- developers integrating LLMs, TTS, and admin workflows into one application

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Initialize the database

```bash
npm run db:generate
npm run db:push
npm run db:seed
```

### 3. Start the frontend

```bash
cd apps/web
npm run dev
```

### 4. Start the backend

```bash
cd apps/api
npm run dev
```

## Default Accounts

- Admin: `admin / Admin@123456`

## First-Time Setup

1. Log in as admin
2. Configure the ElevenLabs API key
3. Configure the Qwen API key
4. Test the connection settings
5. Sync voices
6. Start with `V3 MAX` or the classic workspace

## One-Line Summary

If you are not looking for a page that merely speaks, but for a complete AI voice production system tailored to Portuguese teaching and dubbing workflows, this project was built for exactly that.
