# CofounderAI

A thinking partner for startup founders. Bring a decision, and it takes you through a set process instead of giving a quick chat answer.

## How it works

1. **Classify** the kind of decision.
2. **Probe** with questions about what's missing.
3. **Analyse** the options and point out likely biases.
4. **Recommend** a way forward.

Decisions, messages, tags and metrics are saved, so past choices can be looked up later.

## Stack

- Next.js 14, React 18, TypeScript and Tailwind CSS
- PostgreSQL with Prisma, and NextAuth for sign-in
- AI through Ollama on your own machine, or OpenAI, Anthropic, Google, Groq or OpenRouter
- An Expo mobile app in `apps/mobile`
- Jest tests

## Run it

You need Node 18 or later and a PostgreSQL database.

```bash
npm install
cp .env.example .env    # fill in the database, NextAuth and AI settings
npm run db:push
npm run db:seed         # optional sample data
npm run dev             # http://localhost:3000
```

`npm run dev:mobile` starts the mobile app and `npm test` runs the tests.

The full guide, including free database options, is in [SETUP.md](SETUP.md). Product, design and technical notes are in `prd.md`, `design.md` and `techstack.md`.
