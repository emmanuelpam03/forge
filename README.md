# Forge — AI Agent Workspace

Forge is an AI application I built to explore conversational interfaces, tool-assisted agents, memory, and how to manage context across interactions.

## Features and architecture
- Chat interface and stored conversations
- Agent workflows using LangChain and LangGraph
- Context and memory-related services
- Tool integrations, including optional web search
- Authentication, database persistence, and Redis-related infrastructure
- Background-worker entry point

## Current model setup
The repository currently documents **DeepSeek v4 Flash through OpenRouter** as its inference setup. The architecture includes tools and graph orchestration, but this does not mean it automatically switches models.

## Tech stack
Next.js, React, TypeScript, LangChain, LangGraph, OpenRouter, Better Auth, Prisma, PostgreSQL, Redis, and Tailwind CSS.

## Run locally
```bash
git clone https://github.com/emmanuelpam03/forge.git
cd forge
pnpm install
```
Create a local `.env` with your own credentials. The documented essentials are:
```env
OPENROUTER_API_KEY="your-openrouter-key"
DATABASE_URL="your-database-connection"
```
Additional authentication, Redis, and tool settings may be required depending on enabled features. Optional search uses `TAVILY_API_KEY`.

Prepare your database, then run:
```bash
pnpm dev
```
Open **http://localhost:3000**. When configured, the background worker can run separately with `pnpm start-worker`.

## Checks
```bash
pnpm lint
pnpm test
pnpm build
```

## What I'm exploring
I'm interested in retrieval-augmented generation (RAG), selecting useful context, and building agent tools that do more than generate a single response. These are ongoing exploration areas rather than a claim that every feature is deployed.

[Source code](https://github.com/emmanuelpam03/forge) · [Portfolio](https://emmanuelpam.work)
