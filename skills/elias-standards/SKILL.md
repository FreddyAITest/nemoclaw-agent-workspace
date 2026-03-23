---
name: elias-standards
version: 1.0.0
description: Elias's web development standards, tech stack, and operating patterns. Built from analyzing 15 repos across 4 skill levels.
---

# Elias Standards

Personal skill for web development with Elias. Built from analyzing FreddyAITest's GitHub ecosystem.

## Stack Levels (Oldest → Newest)

| Level | Stack | Repos | Notes |
|-------|-------|-------|-------|
| 1 | Vanilla HTML/CSS/JS | `website-demo`, `WebsiteEditor`, `ai-newsletter-landing` | Plain files, no build step |
| 2 | React + Vite | `ChatGPTTrial`, `LoginScreen`, `Architekt` | Component structure, Tailwind, routing |
| 3 | React + Advanced patterns | `WebsiteLib`, `snake-brainstorm`, `TestingClawd` | Context, hooks, SEO, dark mode, blog systems |
| 4 | Full-stack React | `TestingClawd` | API routes, Netlify functions, external APIs |
| 5 | Astro | `EliasSchoBusiness` | Static site, multi-page, netlify.toml |
| 6 | Next.js + TypeScript | `zero-g` | App Router, TypeScript, Next.js API routes, email sending |

**Preferred stack now:** Next.js + TypeScript (zero-g pattern) for new projects.

## Design Patterns

### Tailwind everywhere
Every React project uses Tailwind CSS with consistent config:
- Dark mode via `ThemeContext` (TestingClawd)
- Custom color variables in `tailwind.config.js`
- `postcss.config.js` for processing

### Routing
- React projects: `react-router-dom` with BrowserRouter
- Next.js: App Router (`app/`) with API routes (`app/api/`)
- Always: 404 page, sitemap.xml, robots.txt

### Dark Mode
Implemented via `ThemeContext` (TestingClawd pattern):
```jsx
// Context wraps App, toggle stored in localStorage
// Theme: light / dark, toggled by button in Header
```

### Components
Standard structure per project:
```
src/
  components/    # Reusable UI (Header, Footer, ThemeToggle)
  pages/         # Route-level components (Home, About, Blog)
  context/       # React Context (ThemeContext)
  App.jsx        # Router + providers
  main.jsx       # Entry point
```

### API Integration (TestingClawd)
- Netlify Functions: `/.netlify/functions/<name>`
- Finnhub API for stock data (with mock data fallback)
- Error handling with graceful fallbacks
- Loading states with skeleton UI

## Content Patterns

### Blog System (WebsiteLib)
- Markdown files in `src/content/blog/`
- Config file: `src/content/blog-posts-config.js`
- Dynamic routes: `/blog/:slug`
- Featured post + auto-count stats on home

### Newsletter
- Mailchimp integration (TestingClawd, ai-insights-docs)
- Privacy/legal pages (GDPR compliance): `datenschutz.html`, `impressum.html`
- Double opt-in setup documented in `NEWSLETTER-SETUP.md`

### SEO
- Per-page title + description
- OG tags
- Sitemap (`sitemap.xml`)
- Robots.txt
- Semantic HTML

## Deployment

### Netlify (primary)
Every project has `netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = "dist"  # or "build" for Next.js
```
- Next.js: `publish = "build"`
- Vite: `publish = "dist"`
- Astro: `publish = "dist"`

### Domain & DNS
- `netlify.toml` with `[[headers]]` for caching
- Privacy policy + imprint required for German audience

## GitHub Workflow

- **Bot accounts**: `FreddyAITest` for repos, `ClawdBot` for automation
- **Branching**: `main` as primary branch
- **Commit style**: descriptive, task-focused
- **Push**: always verify push succeeds

## Skills Available

Elias has a full skill library in TestingClawd/skills/ and ai-insights-docs/skills/. Key ones to use:

| Skill | Use For |
|-------|---------|
| `agentic-coding` | Contract-first implementation, PACT loop, merge-ready code |
| `frontend-design-3` | Bold, distinctive UI — NO generic AI aesthetics |
| `web` | HTML/CSS/JS patterns, framework decision tree, deploy |

## Known APIs & Integrations

- Finnhub (stock data) — TestingClawd
- Mailchimp — ai-insights-docs, TestingClawd
- Firefly AI — WebsiteLib (Adobe Firefly image generation)
- Google Sheets — via api-gateway skill
- Netlify Functions — serverless backend
- ETSY API — EtsyImageBatchCall (image generation pipeline)
- OpenAI Whisper — voice-transcribe skill

## Quality Gates (from agentic-coding)

Before any code is "done":
1. Contract: what exactly are we shipping?
2. Prove it works (test, screenshot, or live demo)
3. Small diffs — one change at a time
4. Handoff: what changed, what to watch, rollback path

## Design Anti-Patterns (from frontend-design-3)

**NEVER use:**
- Inter, Roboto, Arial, Space Grotesk
- Purple gradients on white
- Generic "AI slop" aesthetics
- Cookie-cutter layouts

**ALWAYS:**
- Commit to a bold aesthetic direction
- Unexpected layouts, asymmetry, overlap
- Gradient meshes, noise textures, custom shadows
- High-impact animations, staggered reveals
- Fonts that are distinctive and memorable

## CSS Variables Reference

Tailwind custom colors used across repos:
```js
// tailwind.config.js typical pattern
colors: {
  primary: '#...',
  secondary: '#...',
  accent: '#...',
  dark: '#...',
}
```

## Operating Patterns

- Ideas tracked in `snake-brainstorm` as "brainstorms" array
- Kanban: todo/doing/done as markdown files in memory/
- Bot runs via OpenClaw subagents
- Claude Code used for complex coding sessions
- OpenClaw cron jobs for periodic tasks

## English Notes (Elias is German)

- "which I am having" → "I'm working on" or "I have in mind"
- "a lot of little ideas" → "lots of small ideas"
- Always flag mistakes so he can learn
- Keep comms natural, not over-formal
