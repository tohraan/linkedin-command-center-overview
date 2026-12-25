# LinkedIn Command Center

**A single-user platform for planning, writing, designing and scheduling social content.** Built for my own LinkedIn and Instagram posts.

Built with Next.js 15, React 19, TypeScript, Tailwind CSS v4, Supabase (Postgres, Auth, Storage), Gemini with Groq as the fallback, and Playwright.

> The source code is in a private repository. This page is a public overview of the project.

## What it does

| Surface | What it does |
|---|---|
| **Content Engine** | Runs each post through sourcing, creative direction, writing and review. Every stage is saved and can be retried |
| **Studio** | Drafts posts, checks them against a written voice guide and previews how they will look |
| **Calendar and Queue** | Schedules and publishes through Buffer |
| **Analytics** | Tracks impressions and engagement per post and over time |

## How it works

```mermaid
flowchart LR
    A[Idea or source] --> B[Creative direction]
    B --> C[AI draft: Gemini, Groq fallback]
    C --> D[Voice check]
    D --> E[Carousel render]
    E --> F{My review}
    F -->|approved| G[Scheduled through Buffer]
    F -->|changes| C
```

- **Durable runs:** each stage is stored in Postgres, so a failed step can be retried without starting again.
- **Schema as code:** the database is defined by 52 migrations.
- **Human approval:** nothing is scheduled without my review.
