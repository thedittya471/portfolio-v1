# Dittya's Portfolio

A personal portfolio built with Next.js 16, React 19, TypeScript, Tailwind CSS 4, and PostgreSQL. It includes a password-protected admin panel for updating content without editing code.

## Features

- Profile, about, experience, projects, skills, résumé, and social links.
- Light and dark themes and an interactive dot-field banner.
- GitHub contribution calendar with a bundled snapshot if the activity service is unavailable.
- Admin editor at `/admin`, including project image uploads (PNG, JPEG, WebP, or GIF, up to 4 MB total per save).

## Run with Docker

Requires Docker with Docker Compose.

1. Copy the environment template:

   ```bash
   cp .env.example .env
   ```

2. Set `POSTGRES_PASSWORD`, `ADMIN_PASSWORD`, and `SESSION_SECRET` in `.env` using the requirements below.
3. Build and start the application and database:

   ```bash
   docker compose up --build
   ```

Open [the portfolio](http://localhost:3000) or [the admin panel](http://localhost:3000/admin). Sign in with `ADMIN_PASSWORD`. Set `PORT` in `.env` if port 3000 is occupied.

Docker runs a production build. Rebuild after changing source files. The web container uses the Compose database automatically; it does not use `.env`'s `DATABASE_URL`.

## Deploy on Vercel with Neon

1. Import this GitHub repository in Vercel. Keep the detected Next.js settings.
2. In the Vercel project, open **Storage**, create a Neon Postgres database, and connect it to the project. This sets `DATABASE_URL`. Use the pooled connection URL (its host contains `-pooler`).
3. In **Settings > Environment Variables**, add `ADMIN_PASSWORD` and `SESSION_SECRET` for Production. Generate each with `openssl rand -hex 32`.
4. Redeploy so the new variables take effect, then sign in at `/admin`.

Tables and default content are created on first access. `POSTGRES_PASSWORD`, `PORT`, and `DB_PORT` are only for Docker. If preview deployments share the production `DATABASE_URL`, they edit the live content.

## Local development

Use Node.js 22 (matching the Docker image), npm, and the Docker database:

1. Copy and configure `.env` as described above. Set the password in `DATABASE_URL` to match `POSTGRES_PASSWORD`, and its port to match `DB_PORT`.
2. Start the database and development server:

   ```bash
   docker compose up -d db
   npm ci
   npm run dev
   ```

The development server runs at [http://localhost:3000](http://localhost:3000) and reloads when source files change. To use another port, run `npm run dev -- --port 3002`.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `POSTGRES_PASSWORD` | Password for the Compose PostgreSQL user. Use a long random URL-safe password, since Compose interpolates it directly into a connection URL. |
| `ADMIN_PASSWORD` | Admin login password, at least 12 characters. |
| `SESSION_SECRET` | Secret for signing admin sessions, at least 32 characters. |
| `DATABASE_URL` | PostgreSQL connection URL for the app running outside Docker. The template uses `localhost:5433`. |
| `PORT` | Published web port for Docker; the template uses `3000`. |
| `DB_PORT` | Published database port for Docker; the template uses `5433`. |

Keep `.env` private. For a production deployment, serve the admin panel over HTTPS: production session cookies are marked secure. Admin sessions last 12 hours.

## Content and storage

Use `/admin` to edit portfolio content and upload project images, then select **Save changes**. Content and uploaded images are saved together in PostgreSQL. Tables are created and default content is seeded automatically on first database access.

The public page falls back to `defaultContent` in `lib/portfolio.ts` when the database is unavailable or `DATABASE_URL` is unset. Admin saves and uploaded image retrieval require a working database. Changing the defaults does not overwrite content already saved in PostgreSQL.

Docker stores database data in the `portfolio_db` named volume. `docker compose down` preserves it; `docker compose down -v` deletes it, including saved content and uploaded images. Back up the database before removing the volume.

The avatar and résumé are files in `public/`; replace the sample résumé or update its link in the admin panel. The GitHub calendar account is configured in `app/components/github-activity.tsx`, separately from the editable GitHub social link.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server. |
| `npm run lint` | Run ESLint. |
| `npm run build` | Build for production. |
| `npm start` | Serve the production build after `npm run build`. |

## Project structure

- `app/page.tsx` — public portfolio page.
- `app/components/` — projects, skills, theme toggle, contribution calendar, and visual components.
- `app/admin/` — login, content editor, and server actions.
- `app/api/project-images/[id]/route.ts` — serves uploaded project images.
- `lib/portfolio.ts` — default content, validation, database access, and image storage.
- `lib/admin-auth.ts` — password verification and signed session cookies.
- `public/` — static assets.
- `docker-compose.yml` and `Dockerfile` — PostgreSQL and the standalone production app.
