## Hi, I'm Abbos

Python backend and AI developer from Tashkent, Uzbekistan. I build and run production systems for Telegram bots, web apps and Telegram Mini Apps, with LLM features at the core.

**Open to remote Python backend / AI engineering roles.**

### What I'm building

**[DarsDosh](https://darsdosh.uz)** (formerly OsonPDF): a study assistant for students in Uzbekistan, available as a [Telegram bot](https://t.me/darsdosapp), a website and a Telegram Mini App. I designed, built and operate it on my own.

- **36,000+ users**, about 4,000 new users a month
- AI slide decks, essays and course papers; book and document translation; a voice AI tutor in development
- PDF tools: image to PDF, merge, PDF to Word, OCR for scanned documents
- Click and Payme payments, balance wallet, referral and promo codes
- Admin panel with analytics and an internal AI assistant for support

How it runs: one Python backend serves the bot, the web API and the Mini App. Heavy work (LLM calls, document rendering, translation) runs in Celery workers. Everything ships with Docker Compose on a Linux server, with staging, database migrations, CI checks and security scanning.

Case study: [darsdosh](https://github.com/abbosahmad/darsdosh) (the source code is private).

### Stack

| Area | Tools |
|---|---|
| Backend | Python, FastAPI, Aiogram 3, SQLAlchemy, Pydantic |
| Data and jobs | PostgreSQL, Alembic, Redis, Celery |
| AI | OpenAI API, Gemini API, prompt and tool design, document pipelines |
| Frontend | Next.js, React, TypeScript, Telegram Mini Apps |
| Ops | Docker Compose, Nginx, Linux, GitHub Actions, Semgrep |

### Other projects

- [telegram-premium-emojis](https://github.com/abbosahmad/telegram-premium-emojis): toolkit and AI agent skill for premium custom emojis in Telegram bots (Aiogram 3)
- [Telfonchi-agent](https://github.com/abbosahmad/Telfonchi-agent): AI sales agent for a phone store with function calling for inventory and orders (Node.js, DeepSeek)

### Contact

- Email: abbospcc@gmail.com
- Telegram: [@abboscode](https://t.me/abboscode)
- Upwork: [profile](https://www.upwork.com/freelancers/~015a754b7ac9da6a9b)
