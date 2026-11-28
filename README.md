<div align="center">

<img src="frontend/public/logo.svg" alt="Kakuma ResourceLink logo" width="96">

# Kakuma ResourceLink

**Connecting opportunities, inspiring generations, transforming Kakuma.**

A multilingual platform that brings opportunities, essential services, community stories, alumni mentorship<br>
and community projects together in one place, on the **web** and in an **offline-first Android app**, with **one account**.

<a href="https://kakuma-resource-link.vercel.app"><img src="https://img.shields.io/badge/Open%20the%20web%20app-kakuma--resource--link.vercel.app-075B4B?style=for-the-badge&logo=vercel&logoColor=white" alt="Open the web app"></a>
<a href="https://github.com/Fleur41/Kakuma-ResourceLink/releases/latest/download/Kakuma-ResourceLink.apk"><img src="https://img.shields.io/badge/Download%20the%20Android%20app-APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download the Android APK"></a>

[**Try it live**](#try-it-live) · [**▶ Video walkthrough**](#video-walkthrough) · [**▶ Pitch deck**](https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d) · [Architecture](docs/architecture/ARCHITECTURE.md) · [API](docs/api/API_CONTRACT.md) · [Security](docs/SECURITY.md)

![Django](https://img.shields.io/badge/Django-5.2-0C4B33?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?logo=kotlin&logoColor=white)
![React](https://img.shields.io/badge/React-19%20%2B%20TypeScript-149ECA?logo=react&logoColor=white)
![Tests](https://img.shields.io/badge/tests-268%20passing-12A681)
![Languages](https://img.shields.io/badge/languages-EN%20%C2%B7%20SW%20%C2%B7%20ES%20%C2%B7%20IT%20%C2%B7%20DE-F5A623)

<img src="docs/screenshots/web-home.jpg" alt="Kakuma ResourceLink home page" width="900">

</div>

## Contents

[Overview](#overview) · [Try it live](#try-it-live) · [Features](#features) · [Video walkthrough](#video-walkthrough) · [Pitch deck](#pitch-deck) · [Screenshots](#screenshots) · [Architecture](#architecture) · [Getting started](#getting-started) · [Configuration](#configuration) · [Deployment](#deployment) · [Testing](#testing) · [Documentation](#documentation) · [Project timeline](#project-timeline) · [Roadmap](#roadmap) · [Team](#team)

## Overview

### The problem

Kakuma, in northwest Kenya, is home to one of the largest refugee communities in the world. Yet the information that can change a young person's future, such as a scholarship, a job, a clinic or a training course, is scattered across notice boards, WhatsApp groups and word of mouth. Deadlines are missed not for lack of talent, but because the information never arrives in time. Former residents who have built careers abroad want to give back, but have no reliable way to reach the people they could help. And many residents read in a second language, on phones with weak and expensive connections.

### Our solution

Kakuma ResourceLink gathers this information into a single trusted platform. Residents can find opportunities and services, learn from the journeys of others, connect with alumni mentors and support community projects, in their own language and even while offline. A grounded AI assistant explains listings in plain words, and every piece of community content is reviewed before it is published.

## Try it live

| | Link | Notes |
|---|---|---|
| 🌐 **Web app** | [kakuma-resource-link.vercel.app](https://kakuma-resource-link.vercel.app) | Works in any modern browser, on desktop and mobile |
| 📱 **Android app** | [Download the APK](https://github.com/Fleur41/Kakuma-ResourceLink/releases/latest/download/Kakuma-ResourceLink.apk) (v1.0.0, 3.7 MB) | Android 8.0 or newer · [all releases](https://github.com/Fleur41/Kakuma-ResourceLink/releases) |
| ⚙️ **REST API** | [kakuma-resourcelink-api.onrender.com](https://kakuma-resourcelink-api.onrender.com/api/v1/opportunities/) | [Interactive documentation](https://kakuma-resourcelink-api.onrender.com/api/v1/docs/) · [health check](https://kakuma-resourcelink-api.onrender.com/health/) |

Both apps share the same live backend, so **a single account works on the web and on Android**. Opportunities, services, stories and the alumni network can be browsed without signing in. Demo account credentials are provided to the judges with our submission.

> [!NOTE]
> The live demo runs on free hosting. After roughly 15 minutes of inactivity the API sleeps, so the **first request may take up to a minute**. Opening the [health check](https://kakuma-resourcelink-api.onrender.com/health/) wakes it up.

<details>
<summary><b>Installing the Android app</b></summary>
<br>

1. On an Android phone, open the [APK download link](https://github.com/Fleur41/Kakuma-ResourceLink/releases/latest/download/Kakuma-ResourceLink.apk).
2. Open the downloaded file. If prompted, allow your browser or file manager to **install unknown apps**.
3. Tap **Install**, then open **Kakuma ResourceLink**.

This is a demo build signed for direct installation; the app is not yet published on Google Play. Opportunities and stories you have opened remain readable offline.

</details>

## Features

### Five pillars and an assistant

| | |
|---|---|
| 🎓 **Opportunities** | Scholarships, jobs, training and internships, with search, filters, bookmarks and deadline reminders |
| 🏥 **Services** | A directory of health, legal, education and other services, each marked as verified or not |
| 📖 **Stories** | Residents and alumni share their journeys to inspire others; every story is reviewed before publication |
| 🤝 **Alumni mentorship** | Former residents around the world offer mentoring, and members can request it in a few taps |
| 🌱 **Community projects** | Members pledge time, skills or support; a pledge is a commitment, never a payment |
| 🤖 **AI assistant** | Explains listings, summarises stories and translates, using only what is published on the platform |

### Design principles

- **Grounded, honest AI.** For every question, the assistant retrieves matching published listings and answers only from them, citing its sources. It never invents opportunities and never decides eligibility or refugee status. When it cannot help, it says so instead of guessing. It can run entirely on our own server through Ollama, so conversations never leave it.
- **Built for weak connections.** The Android app stores opportunities and stories for offline reading, shows a clear offline banner, queues bookmarks until the connection returns and saves story drafts automatically.
- **Genuinely multilingual.** English, Kiswahili, Español, Italiano and Deutsch across both apps and the server, so emails, error messages and notifications reach each person in their own language.
- **Safe by design.** Content is moderated before it is published; rejections come with a kind, specific reason that only the author sees; alumni profiles are opt-in and can be hidden at any time; the story editor warns against sharing case numbers; and every moderator decision is recorded in an audit log.

## Video walkthrough

A three-minute tour of the website, the Android app and the backend, available in two versions with the same content.

<table>
  <tr>
    <td width="50%"><a href="docs/videos/walkthrough-narrated.mp4"><img src="docs/videos/video-narrated.jpg" alt="Play the narrated walkthrough video"></a><br><sub><b>▶ <a href="docs/videos/walkthrough-narrated.mp4">With narration</a></b>: a voice explains each step</sub></td>
    <td width="50%"><a href="docs/videos/walkthrough-silent.mp4"><img src="docs/videos/video-silent.jpg" alt="Play the silent walkthrough video with captions"></a><br><sub><b>▶ <a href="docs/videos/walkthrough-silent.mp4">With captions</a></b>: on-screen text explains each step</sub></td>
  </tr>
</table>

<details>
<summary><b>Chapters</b></summary>

| Time | Part | What you see |
|---|---|---|
| 0:00 | Pitch | The problem in Kakuma and our solution |
| 0:32 | **Website** | Browsing as a guest |
| 0:40 | | Amina searches and filters opportunities |
| 0:49 | | "Explain with AI" answers from published listings, with sources |
| 1:01 | | Stories, with automatic drafts and a privacy tip |
| 1:09 | | The alumni network and mentors |
| 1:17 | | Community projects and pledges |
| 1:25 | | A moderator reviews a story |
| 1:33 | | The entire site in Kiswahili |
| 1:41 | **Android app** | The same account on a phone |
| 1:48 | | Search and category filters |
| 1:54 | | Opportunity details |
| 2:01 | | Airplane mode: saved content still opens |
| 2:08 | | Stories and the alumni network |
| 2:19 | | The AI assistant on the phone |
| 2:27 | **Backend** | Architecture: Django REST, PostgreSQL and a local AI model with Ollama |
| 2:37 | | The documented API and its security |
| 2:47 | Close | Tests, next steps and thanks |

</details>

## Pitch deck

<a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-01-cover.jpg" alt="Pitch deck cover: Kakuma ResourceLink" width="100%"></a>

**[▶ Open the pitch deck](https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d)** to present it in the browser or download it as PowerPoint or PDF.

<details open>
<summary><b>All slides</b></summary>
<br>

<table>
  <tr>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-02-problem.jpg" alt="Slide 2: The problem"></a><br><sub><b>2.</b> The problem</sub></td>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-03-solution.jpg" alt="Slide 3: One platform, five pillars"></a><br><sub><b>3.</b> One platform, five pillars</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-04-different.jpg" alt="Slide 4: What makes it different"></a><br><sub><b>4.</b> What makes it different</sub></td>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-05-journey.jpg" alt="Slide 5: The demo: Amina’s journey"></a><br><sub><b>5.</b> The demo: Amina’s journey</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-06-assistant.jpg" alt="Slide 6: An AI that explains, never decides"></a><br><sub><b>6.</b> An AI that explains, never decides</sub></td>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-07-phone.jpg" alt="Slide 7: Built for weak connections"></a><br><sub><b>7.</b> Built for weak connections</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-08-safety.jpg" alt="Slide 8: Safe by design"></a><br><sub><b>8.</b> Safe by design</sub></td>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-09-architecture.jpg" alt="Slide 9: How it fits together"></a><br><sub><b>9.</b> How it fits together</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-10-numbers.jpg" alt="Slide 10: What we built"></a><br><sub><b>10.</b> What we built</sub></td>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-11-next.jpg" alt="Slide 11: What’s next"></a><br><sub><b>11.</b> What’s next</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-12-thanks.jpg" alt="Slide 12: Thank you"></a><br><sub><b>12.</b> Thank you</sub></td>
    <td width="50%"><a href="https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d"><img src="docs/slides/slide-13-qa1.jpg" alt="Slide 13: Judge questions (1 of 2)"></a><br><sub><b>13.</b> Judge questions (1 of 2)</sub></td>
  </tr>
</table>

</details>

## Screenshots

### Web app

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/web-opportunities.png" alt="Opportunities with filters"><br><sub><b>Find opportunities</b>: search, categories and filters</sub></td>
    <td width="50%"><img src="docs/screenshots/web-opportunity.png" alt="Opportunity details"><br><sub><b>Opportunity details</b>: save, apply or explain with AI</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web-assistant.png" alt="AI assistant"><br><sub><b>AI assistant</b>: answers only from published listings</sub></td>
    <td><img src="docs/screenshots/web-stories.jpg" alt="Stories"><br><sub><b>Kakuma stories</b>: journeys shared by the community</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web-alumni.png" alt="Alumni network"><br><sub><b>Alumni network</b>: find a mentor anywhere in the world</sub></td>
    <td><img src="docs/screenshots/web-projects.png" alt="Community projects"><br><sub><b>Community projects</b>: pledges are commitments, not payments</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web-story-editor.png" alt="Story editor"><br><sub><b>Write a story</b>: automatic drafts and a privacy tip</sub></td>
    <td><img src="docs/screenshots/web-moderation.png" alt="Moderation"><br><sub><b>Moderation</b>: every story is reviewed before publication</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/web-home-sw-dark.jpg" alt="Home page in Kiswahili, dark mode"><br><sub><b>Kiswahili and dark mode</b>: the entire site adapts</sub></td>
    <td><img src="docs/screenshots/web-login.png" alt="Sign in"><br><sub><b>Sign in</b>: one account for web and Android</sub></td>
  </tr>
</table>

### Android app

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-home.png" alt="Android home" width="220"><br><sub><b>Home</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile-explore.png" alt="Android opportunities" width="220"><br><sub><b>Explore</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile-opportunity.png" alt="Android opportunity details" width="220"><br><sub><b>Opportunity</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/mobile-stories.png" alt="Android stories" width="220"><br><sub><b>Stories</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile-alumni.png" alt="Android alumni network" width="220"><br><sub><b>Alumni network</b></sub></td>
    <td align="center"><img src="docs/screenshots/mobile-assistant.png" alt="Android AI assistant" width="220"><br><sub><b>AI assistant</b></sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart TB
    web["<b>Web app</b><br>React + TypeScript<br>Five languages, any browser"]
    app["<b>Android app</b><br>Kotlin + Jetpack Compose<br>Offline-first with Room"]
    api["<b>Backend API</b><br>Django REST Framework<br>Authentication, moderation, AI grounding"]
    db[("<b>PostgreSQL</b><br>Users, listings, stories, conversations")]
    files[("<b>Object storage</b><br>Uploaded images")]
    ai["<b>AI provider</b><br>Ollama (local), Gemini, OpenAI or Claude<br>Grounded on published listings"]
    web -- "one account, one API" --> api
    app -- "one account, one API" --> api
    api --> db
    api --> files
    api --> ai
```

Both clients share a single backend, database and sign-in, based on JWT with rotating refresh tokens. The platform has no Firebase dependency, and AI provider keys never leave the server.

| Component | Technology | Source |
|---|---|---|
| Backend API | Django 5.2 · Django REST Framework · PostgreSQL 16 · Simple JWT · drf-spectacular | [`backend/`](backend/) |
| Android app | Kotlin · Jetpack Compose · MVVM with Clean Architecture · Hilt · Room · Retrofit · Paging · WorkManager | [`mobile/`](mobile/) ([guide](mobile/README.md)) |
| Web app | React 19 · TypeScript · Vite · TanStack Query · Tailwind CSS · i18next · PWA | [`frontend/`](frontend/) ([guide](frontend/README.md)) |

## Getting started

### Prerequisites

Python 3.11+, Docker, Node.js 22+ and, for the Android app, Android Studio.

### Run locally

```bash
# 1. Backend and database
cd backend
cp .env.example .env              # set DJANGO_SECRET_KEY and an AI provider (see Configuration)
docker compose up -d db           # PostgreSQL 16 on localhost:5432
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python manage.py migrate
python manage.py seed_testdata    # fictional sample data and test accounts
python manage.py runserver 0.0.0.0:8000

# 2. Web app (in a new terminal)
cd frontend && npm install && npm run dev        # http://localhost:5173

# 3. Android app (with an emulator running)
adb reverse tcp:8000 tcp:8000
cd mobile && ./gradlew :app:installDebug
```

Alternatively, run the backend together with a production build of the web app in Docker: `cd backend && docker compose --profile full up --build` (API on port 8000, web app on http://localhost:8080).

**Local endpoints:** API at `http://localhost:8000/api/v1/` · interactive docs at `/api/v1/docs/` · Django admin at `/admin/`

### Test accounts

`seed_testdata` creates the accounts below. Locally they all use the password `Admin@123`, or the one passed with `--password`.

| Role | Account |
|---|---|
| Member (main demo persona) | `amina@demo.kakuma.test` |
| Alumni mentor | `daniel@demo.kakuma.test` |
| Moderator | `moderator@demo.kakuma.test` |
| Administrator (also Django admin) | `admin@kakuma.test` |
| Member who uses Kiswahili | `halima.abdi@kakuma.test` |

The sample data covers every state the apps handle: stories in draft, in review and returned for changes; mentorship requests in all five states; projects awaiting approval; pledges; and closed or rolling deadlines. The command is safe to re-run and refuses to run when `DEBUG` is off.

## Configuration

All settings are read from environment variables (`backend/.env` locally). Restart `runserver` after editing `.env`.

### AI assistant

`POST /api/v1/ai/chat/` supports four tasks: `chat`, `explain_opportunity`, `summarize_story` and `translate`. Choose a provider:

| Provider | Settings | Notes |
|---|---|---|
| **Ollama** (local, no key) | `AI_PROVIDER=ollama`, `AI_MODEL=gemma3:12b` | `brew install ollama && ollama pull gemma3:12b`. Nothing leaves the server, and it handles Kiswahili well |
| **Google Gemini** or any OpenAI-compatible API | `AI_PROVIDER=compatible`, `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL` | Used by the live demo on Gemini's free tier: `AI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/`, `AI_MODEL=gemini-3.5-flash-lite` |
| **OpenAI** | `AI_PROVIDER=openai`, `OPENAI_API_KEY` | Conversations are stored only in our database (`store=False`) |
| **Claude** | `AI_PROVIDER=anthropic`, `ANTHROPIC_API_KEY`, `AI_MODEL` | Server-side refusal fallback via `AI_ENABLE_FALLBACKS` |

Without a working provider, the endpoint returns `503 ai_unavailable`. It never fabricates an answer.

### Email and password reset

Users who forget their password receive a six-digit code by email, valid for 15 minutes, with five attempts and at most one new code per minute, on both web and Android. Set `EMAIL_BACKEND`, `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD` (for Gmail, use an app password). Without them, emails are printed to the server console.

## Deployment

The live demo runs entirely on free tiers:

| Component | Host | Configuration |
|---|---|---|
| Backend API | [Render](https://render.com) web service (Python, Frankfurt) | [`render.yaml`](render.yaml) Blueprint |
| Database | Render PostgreSQL | Created by the same Blueprint |
| Uploaded images | [Supabase Storage](https://supabase.com/docs/guides/storage) (S3-compatible, public bucket) | `AWS_*` variables on Render |
| AI assistant | [Google Gemini API](https://ai.google.dev) (free tier) | `AI_*` variables on Render |
| Web app | [Vercel](https://vercel.com) | [`frontend/vercel.json`](frontend/vercel.json) |
| Android app | APK on [GitHub Releases](https://github.com/Fleur41/Kakuma-ResourceLink/releases) | Release builds call the Render API |

<details>
<summary><b>Deploy your own instance</b></summary>
<br>

1. **Backend.** In Render, choose **New → Blueprint** and select this repository. Render creates the API and the database from `render.yaml`, generates the Django secret key and prompts for the remaining secrets. Migrations run automatically on every start.
2. **Image storage.** Create a public bucket (for example `media` in Supabase Storage) and an S3 access key, then set `AWS_STORAGE_BUCKET_NAME`, `AWS_S3_ENDPOINT_URL`, `AWS_S3_REGION_NAME`, `AWS_S3_CUSTOM_DOMAIN`, `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Any S3-compatible service works, including Cloudflare R2, Backblaze B2 and AWS S3.
3. **AI assistant.** Set `AI_PROVIDER`, `AI_MODEL` and the matching key, as described under [Configuration](#ai-assistant).
4. **Sample data (optional).** From your machine, using the database's external connection URL:
   ```bash
   cd backend
   DATABASE_URL='<external database URL>' DJANGO_SETTINGS_MODULE=config.settings.development \
     python manage.py seed_testdata --password '<a strong password>'
   ```
5. **Web app.** In Vercel, import the repository with **Root Directory** set to `frontend`, and add `VITE_API_URL=https://<your-api>.onrender.com/api/v1` before the first build.
6. **Connect the two.** On Render, set `CORS_ALLOWED_ORIGINS` and `CSRF_TRUSTED_ORIGINS` to the Vercel address, without a trailing slash.
7. **Android.** Build with `./gradlew assembleRelease -Pkakuma.apiUrl=https://<your-api>.onrender.com/api/v1/`, or change the default in `mobile/app/build.gradle.kts`.

Render's free plan blocks outgoing email, so password-reset codes appear in the service logs instead. A paid plan removes this limit and the cold starts.

</details>

## Testing

| Component | Command | Tests |
|---|---|---|
| Backend | `cd backend && pytest` | 129, run against PostgreSQL, with the AI provider always mocked |
| Android | `cd mobile && ./gradlew testDebugUnitTest` (and `connectedDebugAndroidTest`) | 80 unit and 6 instrumented |
| Web app | `cd frontend && npm test` | 53 |

## Documentation

| Document | Description |
|---|---|
| [Pitch deck](https://claude.ai/artifact/SreioSxkyP9CdeBQNBWm1d) | The project pitch, slide by slide |
| [Demo guide](docs/DEMO_GUIDE.html) and [demo script](docs/DEMO_SCRIPT.md) | How to present the platform live, step by step |
| [Architecture](docs/architecture/ARCHITECTURE.md) | System design, data model (ERD) and roadmap |
| [API contract](docs/api/API_CONTRACT.md) and [OpenAPI schema](docs/api/openapi.yaml) | Every endpoint, request and response |
| [Design system](docs/designs/DESIGN_SYSTEM.md) | Design tokens, components and screen inventory |
| [Security review](docs/SECURITY.md) | Threat model, safeguards and pre-launch checklist |

Server-side translations (Kiswahili, Spanish, Italian and German) live in [`backend/locale/`](backend/locale/). After changing a string, run `makemessages`, translate, run `compilemessages`, and commit both the `.po` and `.mo` files.

## Project timeline

| Period | What we built | Commits |
|---|---|---|
| **Before the hackathon**<br>24–26 November | The foundations: the Django REST API and PostgreSQL database, the offline-first Android app, the React web app, moderation, the alumni mentorship network, community projects, five languages, and the AI assistant on a local model | 63 |
| **During the 36-hour hackathon**<br>27 Nov 01:00 – 28 Nov 13:00 EAT | Password reset with a six-digit code sent by real email (SMTP) on web and Android · the Gemma 3 12B model for better Kiswahili and a working "New chat" in both apps · the logo on the sign-in and sign-up pages · smoother search on Android · flags in the story and profile language pickers · this README with screenshots, the pitch deck and the video walkthroughs | 15 |
| **After the deadline**<br>28 November, for the live demo | Backend on Render, web app on Vercel, image storage on Supabase and the AI assistant on Google Gemini's free tier · the Android APK as a GitHub release · the demo guide, the project timeline and this README's final edit | 14 |

The complete history is available in the [commit log](https://github.com/Fleur41/Kakuma-ResourceLink/commits/develop).

## Roadmap

- **Partner-verified listings**, validated with organisations working in Kakuma
- **SMS access** for residents with basic phones
- **Production hosting**: always-on servers, a dedicated domain and the Android app on Google Play
- **Moderator alerts** when new content is waiting for review

## Team

| Name | Role | GitHub |
|---|---|---|
| Simon Muriithi | Lead developer: backend API and database, Android app, web app, AI assistant, translations, tests and documentation | [@Fleur41](https://github.com/Fleur41) |
| Halkano Malise | Research, user testing, frontend and visual design, and the pitch | [@malise5](https://github.com/malise5) |

## Content policy

All sample data is **fictional** and intended for testing and demonstrations only: organisations are generic and people are invented. Before a real launch, it will be replaced with listings verified in partnership with organisations working in Kakuma.
