# Commons – community platform

Chat (direct and group), Feed (Instagram-style posts), Reels, Status (24-hour stories), Blog (Hashnode-style articles with VS Code-style code blocks) and Jobs (a hiring portal), with email verification and optional two-step verification.

## Run it

1. Install Node.js 18 or newer.
2. `npm install`
3. `copy .env.example .env` (Windows) or `cp .env.example .env`, then run `npm run genkey` and paste the result after `ENCRYPTION_KEY=`.
   Back this key up: without it encrypted data cannot be read.
4. `npm start`, then open http://localhost:3000

### Email (verification codes, password reset)

Fill `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM` in `.env` (any SMTP service works: your company mail server, Brevo, Mailgun, Amazon SES...).
If `SMTP_HOST` is empty, emails are **printed in the terminal** instead, so you can copy the 6-digit code while testing on your own computer.

### Two-step verification

Any member can turn it on from the 🔒 Security button (Google Authenticator, Microsoft Authenticator, Authy...). Backup codes are shown once.
Set `REQUIRE_HR_2FA=1` to make it compulsory before recruiters can publish jobs.

## Jobs portal

- Members: search by keyword, category, location, work mode, type, experience, salary; save jobs; apply with a PDF resume; track status.
- Employers: Jobs → "For employers" → set up a recruiter account with a **company email** (Gmail/Yahoo etc. are refused). Verify the email with the 6-digit code. Colleagues with the same email domain join the same company automatically, and the company gets a "Verified" badge.
- A job lists the company email, description, responsibilities, requirements, benefits, salary, experience and a step-by-step **interview process**.
- Recruiters see applicants, download resumes and move candidates through Applied → Shortlisted → Interview → Offer → Hired / Not selected.
- Members can report a job. Reports are stored in the `job_reports` table (there is no moderator screen yet).

## Security built in

bcrypt passwords, HttpOnly SameSite cookies, CSRF checks, rate limits, strict Content-Security-Policy, encrypted private details and messages, codes tied to the exact email they were sent to (5 tries, 15 minutes), single-use backup codes, uploads checked by real file header and served only to people allowed to see them.

## Before going live

Use HTTPS only (Caddy or nginx), set `NODE_ENV=production` and `TRUST_PROXY=1`, configure SMTP, back up `data/`, `uploads/` and your `ENCRYPTION_KEY` together.

## Docker

See DOCKER.md for the Dockerfile commands to build the image and push it to Docker Hub.

## Not included yet

Moderator/admin screens, notifications, virus scanning of uploads, server-side video length checks (needs ffprobe), end-to-end encryption.

-------------------------------------------------*********************************************-----------------------------------------------

# Commons – Community Platform (Website + Server)

Commons is a private, all-in-one website for a community. Members can chat, share photos and videos, post short videos, write articles with nicely coloured code, and find or post jobs, with secure sign-in, email verification and optional two-step verification.

> This repository holds the **website and the server (backend + database)**.
> The Android app is in a separate repository: **commons-android** (add its link here).

---

## Contents

1. [What can it do?](#1-what-can-it-do)
2. [How the pieces fit together](#2-how-the-pieces-fit-together)
3. [Folder structure](#3-folder-structure)
4. [Quick start: run it on your own computer](#4-quick-start-run-it-on-your-own-computer)
5. [Settings (the .env file)](#5-settings-the-env-file)
6. [Email setup](#6-email-setup)
7. [Using the app](#7-using-the-app)
8. [Run it with Docker](#8-run-it-with-docker)
9. [Put it on a real server (HTTPS)](#9-put-it-on-a-real-server-https)
10. [Planned: AWS cloud](#10-planned-aws-cloud)
11. [Security](#11-security)
12. [Backup, restore and updates](#12-backup-restore-and-updates)
13. [Troubleshooting](#13-troubleshooting)
14. [For developers](#14-for-developers)
15. [Known limits](#15-known-limits)
16. [License](#16-license)

---

## 1. What can it do?

| Area         | What members can do                                                                                                                                                                                                                                                                            |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Chat**     | One-to-one and group chats, photos and videos, reply, emoji reactions, edit and delete your own messages, typing and online status, #hashtags                                                                                                                                                  |
| **Status**   | WhatsApp-style status (photo, video up to 30 seconds, or text) that disappears after 24 hours, with a list of who viewed it                                                                                                                                                                    |
| **Reels**    | Instagram-style short vertical videos (up to 60 seconds): like, comment, share, follow                                                                                                                                                                                                         |
| **Feed**     | Instagram-style posts with up to 10 photos or videos, 16 photo filters, double-tap to like, comments, saves, Explore, hashtag pages and profiles                                                                                                                                               |
| **Blog**     | Hashnode-style articles written in Markdown with live preview, cover image, tags, series, likes, comments, bookmarks and followers. **Code looks like VS Code**: colours, rainbow brackets, line numbers, indent guides, and 4 colour themes. Pasted code is detected and tidied automatically |
| **Jobs**     | A job portal. Job seekers search by category, location, work mode, experience and salary, apply with a PDF resume and track their application. Recruiters (HR) post jobs with the company email, details and the **interview process**, and manage applicants                                  |
| **Security** | Email verification with a 6-digit code, two-step verification with an authenticator app (plus backup codes), password reset by email, encrypted private details                                                                                                                                |

## 2. How the pieces fit together

```
 Phone / Computer (browser)  ──►  Node.js server  ──►  Database file (SQLite)
                                        │
                                        └──►  uploads folder (photos, videos, resumes)
```

- **Website**: the files in `public/` that the browser shows.
- **Server (backend)**: the files in `server/`. It checks sign-in, saves data and sends live chat messages.
- **Database**: one file, `data/chat.db`, created automatically.
- **Uploads**: photos, videos and resumes go in the `uploads/` folder.
- The **Android app** simply opens this website. It needs this server to be running somewhere it can reach.

## 3. Folder structure

```
commons-web/
├── package.json            List of tools the app needs and the start command
├── .env.example            Template for your settings (copy to .env)
├── docker.env.example      Template for settings when using Docker
├── Dockerfile              Recipe that builds the Docker image
├── docker-compose.yml      One-command Docker start
├── .dockerignore           Files kept out of the Docker image
├── .gitignore              Files kept out of Git (secrets, database, uploads)
├── DOCKER.md               Docker commands (build, run, push, backup)
├── README.md               This file
│
├── server/                 THE BACKEND
│   ├── index.js            Starts the server, security headers, live chat
│   ├── db.js               Creates the database tables
│   ├── crypto.js           Encrypts private data
│   ├── mailer.js           Sends emails (or prints them in the terminal)
│   ├── codes.js            6-digit email codes
│   ├── twofa.js            Authenticator-app codes and backup codes
│   ├── auth.js             Sign up, sign in, sign out, sessions
│   ├── account.js          Email check, two-step setup, password change/reset
│   ├── api.js              Chats, uploads, private profile
│   ├── chat.js             Chat message helpers
│   ├── blog.js             Blog articles, comments, followers
│   ├── social.js           Status and Reels
│   ├── feed.js             Feed posts
│   └── jobs.js             Job portal (companies, jobs, applications)
│
├── public/                 THE WEBSITE
│   ├── index.html          The single page of the app
│   ├── css/style.css       All colours and layout
│   └── js/
│       ├── app.js          Sign-in, chat, navigation
│       ├── account.js      Security screens
│       ├── feed.js         Feed screens
│       ├── social.js       Status and Reels screens
│       ├── blog.js         Blog screens and editor
│       ├── markdown.js     Turns articles into pages, colours code
│       ├── format.js       Fixes code indentation
│       └── jobs.js         Job portal screens
│
├── data/                   Created automatically: the database (NOT in Git)
└── uploads/                Created automatically: photos, videos, resumes (NOT in Git)
```

## 4. Quick start: run it on your own computer

You do not need to know programming. Copy each command exactly.

**What you need to install first (once):**

- **Node.js** (the engine that runs the server): https://nodejs.org, choose the LTS version, **version 20 or newer**. Check with `node -v`.
- **Git** (to download the code): https://git-scm.com. Check with `git --version`.

**Steps** (use Command Prompt on Windows, Terminal on Mac/Linux):

1. Download the code and go into the folder:
   ```
   git clone https://github.com/YOUR_GITHUB_USERNAME/commons-web.git
   cd commons-web
   ```
2. Install the tools the app needs (takes a minute):
   ```
   npm install
   ```
3. Create your settings file:
   - Windows: `copy .env.example .env`
   - Mac/Linux: `cp .env.example .env`
4. Create your secret key. It protects private data:
   ```
   npm run genkey
   ```
   It prints a long line of 64 letters and numbers. Copy it.
5. Open the settings file (`notepad .env` on Windows) and paste the key after `ENCRYPTION_KEY=` (no spaces, no quotes). Save the file.
   **Keep a safe copy of this key.** Without it, encrypted data (private details, messages, two-step codes) can never be read again.
6. Start the app:
   ```
   npm start
   ```
   You should see: `Commons is running at http://localhost:3000`
7. Open your browser at **http://localhost:3000**, click **Create an account** and sign up.
8. The app sends a 6-digit email code. Until you set up email (section 6), **the code appears in the black terminal window**. Copy it from there.

To stop the app press `Ctrl + C` in the terminal.

## 5. Settings (the .env file)

| Setting                                            | What it does                                                                                           | Default                             |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ----------------------------------- |
| `ENCRYPTION_KEY`                                   | **Required.** 64-character secret from `npm run genkey`                                                | none                                |
| `PORT`                                             | Port number the site uses                                                                              | `3000`                              |
| `NODE_ENV`                                         | `development` for testing, `production` for a real server                                              | `development`                       |
| `INVITE_CODE`                                      | If set, people need this code to create an account                                                     | empty (open sign-up)                |
| `SESSION_DAYS`                                     | How long a sign-in lasts                                                                               | `7`                                 |
| `TRUST_PROXY`                                      | Set to `1` when the site sits behind a proxy such as Caddy, nginx or a cloud load balancer             | `0`                                 |
| `HTTPS_ONLY`                                       | `1` = secure cookies and HTTPS rules, `0` = allow plain http. Default is on when `NODE_ENV=production` | automatic                           |
| `REQUIRE_HR_2FA`                                   | `1` = recruiters must turn on two-step verification before publishing jobs                             | `0`                                 |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | Your email server (section 6)                                                                          | empty                               |
| `MAIL_FROM`                                        | The "from" name and address on emails                                                                  | `Commons <no-reply@yourdomain.com>` |

After changing `.env`, stop the app (`Ctrl + C`) and run `npm start` again.

## 6. Email setup

The app sends emails for verification codes and password reset.

- **Testing on your computer:** leave `SMTP_HOST` empty. Emails are **printed in the terminal** so you can copy the code.
- **Real use:** fill in the SMTP settings from any email provider (your company mail server, Brevo, Mailgun, Amazon SES, etc.):
  ```
  SMTP_HOST=smtp.yourprovider.com
  SMTP_PORT=587
  SMTP_USER=your-username
  SMTP_PASS=your-password
  MAIL_FROM=Commons <no-reply@yourdomain.com>
  ```

## 7. Using the app

- **Top-left of the sidebar:** the **+** button starts a chat or a group. The four coloured buttons open **Feed**, **Reels**, **Blog** and **Jobs**. Each has a **‹ Chats** button to go back.
- **Bottom-left:** **Profile** (name and private details only you can see), **Security** and **Sign out**.
- **Verify your email:** a yellow bar appears until you confirm the 6-digit code. Verified email is needed to apply for jobs.
- **Two-step verification:** Security → _Set up two-step verification_. Scan the QR code with Google Authenticator, Microsoft Authenticator or Authy, enter the 6-digit code, and **save the backup codes** it shows once.
- **Post code in the Blog:** paste your code into the article editor. It becomes a coloured code block automatically with the indentation fixed. You can also press **Code block** or **Tidy code** in the toolbar. The theme menu on each code box switches between Dark+, Monokai, Dracula and Light+.
- **Post jobs (recruiters):** Jobs → **For employers**. Use your **company email** (Gmail, Yahoo and similar are refused), confirm it with the code, then **Post a job**. A company becomes **Verified** once someone confirms an email at its own domain. Colleagues with the same email domain join the same company.
- **Apply for jobs:** open a job, press **Apply now**, add an optional PDF resume and note. Track progress under **My applications**.

| Upload                       | Limit                                                  |
| ---------------------------- | ------------------------------------------------------ |
| Chat photos/videos           | 25 MB                                                  |
| Status, Reels, Feed posts    | 50 MB each (Reels up to 60 s, Status video up to 30 s) |
| Blog article images / videos | 5 MB / 40 MB                                           |
| Resumes                      | PDF, 5 MB                                              |

## 8. Run it with Docker

Docker packages the app so it runs the same everywhere. Install **Docker Desktop** first: https://www.docker.com/products/docker-desktop

Replace `YOUR_USER` with your Docker Hub username. Run in the folder that has the `Dockerfile`.

1. Create the settings file and key:
   ```
   copy docker.env.example docker.env
   node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
   ```
   Open `docker.env`, paste the key after `ENCRYPTION_KEY=` (no quotes).
2. Build the image:
   ```
   docker build -t YOUR_USER/commons:1.0.0 -t YOUR_USER/commons:latest .
   ```
3. Run it on your computer:
   ```
   docker run -d --name commons -p 3000:3000 --env-file docker.env -e HTTPS_ONLY=0 -v commons-data:/app/data -v commons-uploads:/app/uploads YOUR_USER/commons:1.0.0
   ```
   Open http://localhost:3000. See emails/codes with `docker logs -f commons`.
4. Push to Docker Hub:
   ```
   docker login -u YOUR_USER
   docker push YOUR_USER/commons:1.0.0
   docker push YOUR_USER/commons:latest
   ```
5. Run it anywhere else:
   ```
   docker pull YOUR_USER/commons:1.0.0
   docker run -d --name commons --restart unless-stopped -p 3000:3000 --env-file docker.env -v commons-data:/app/data -v commons-uploads:/app/uploads YOUR_USER/commons:1.0.0
   ```

Useful commands: `docker ps` (running), `docker stop commons`, `docker start commons`, `docker rm -f commons` (remove the container; your data stays in the volumes). See `DOCKER.md` for updating and backups.

**Docker Compose:** edit the `image:` line in `docker-compose.yml`, then run `docker compose up -d --build`.

## 9. Put it on a real server (HTTPS)

Real users need a web address with **HTTPS** (the padlock). Example on a Linux server with Docker and a domain name pointing at it:

1. Run the container so only the server itself can reach it, and tell it that a proxy sits in front:
   ```
   docker run -d --name commons --restart unless-stopped -p 127.0.0.1:3000:3000 --env-file docker.env -e TRUST_PROXY=1 -v commons-data:/app/data -v commons-uploads:/app/uploads YOUR_USER/commons:1.0.0
   ```
   (Do **not** add `HTTPS_ONLY=0` here.)
2. Install **Caddy** (https://caddyserver.com/docs/install). It gets and renews HTTPS certificates by itself. Put this in its `Caddyfile`:
   ```
   commons.yourdomain.com {
       reverse_proxy localhost:3000
   }
   ```
3. Open ports **80** and **443** (not 3000) in the server's firewall.
4. Fill in the email settings (section 6) in `docker.env` and restart the container.

## 10. Planned: AWS cloud

> **Status: planned, not done yet.** The ideas below are the intended direction. They are not set up in this repository.

- Run the Docker image on AWS (for example EC2, or ECS).
- HTTPS with your own domain (Route 53 plus a load balancer or Caddy).
- Send emails through Amazon SES (SMTP settings in section 6).
- Store uploads on Amazon S3 (needs code changes).
- Move the database from the SQLite file to a managed database such as Amazon RDS (PostgreSQL) so more than one server can run (needs code changes).
- Until then, run **one** server and keep `data/` and `uploads/` on persistent disk volumes.

## 11. Security

- Passwords are stored as bcrypt hashes. Minimum length is 10 characters.
- Sign-in uses a random token in a protected cookie (HttpOnly, SameSite=Strict, Secure on HTTPS). Only a hash of the token is stored. Sign-out ends the session on the server.
- Email codes: 6 digits, valid 15 minutes, 5 tries, and only for the exact email address they were sent to.
- Two-step verification with authenticator apps, plus one-time backup codes.
- Private details, chat messages and two-step secrets are encrypted in the database (AES-256-GCM).
- Strict Content-Security-Policy, CSRF protection, rate limits on sign-in and posting.
- Uploads are checked by their real file type and served only to people allowed to see them.
- Recruiters must use a company email; free email providers are refused.

**Never upload `.env` or `docker.env` to GitHub.** They are already listed in `.gitignore`.
Messages are encrypted on the server, but this is **not** end-to-end encryption: the server can read them.

## 12. Backup, restore and updates

- **Without Docker:** stop the app, then copy the `data/` and `uploads/` folders **and** your `ENCRYPTION_KEY` to a safe place. To restore, put them back.
- **With Docker:**
  ```
  docker run --rm -v commons-data:/data -v "%cd%":/backup alpine tar czf /backup/commons-data.tgz -C /data .
  docker run --rm -v commons-uploads:/data -v "%cd%":/backup alpine tar czf /backup/commons-uploads.tgz -C /data .
  ```
  (In PowerShell use `${PWD}` instead of `%cd%`.)
- **Update the code:** `git pull`, then `npm install`, then restart. For Docker, rebuild with a new version tag (see `DOCKER.md`).

## 13. Troubleshooting

| Problem                                | Fix                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `Cannot find module ...`               | Run `npm install`                                                                                       |
| `ENCRYPTION_KEY is missing or invalid` | Do step 4 and 5 of the quick start; the key must be exactly 64 characters                               |
| `EADDRINUSE` / port already in use     | Change `PORT` in `.env`, or close the other program using it                                            |
| Problems installing `better-sqlite3`   | Run `npm approve-scripts better-sqlite3` then `npm rebuild better-sqlite3`. Use the Node.js LTS version |
| Cannot stay signed in on plain http    | You are in production mode without HTTPS. Set `HTTPS_ONLY=0` for testing, or use HTTPS                  |
| No verification email arrives          | SMTP is empty, so the code is in the terminal (or `docker logs commons`)                                |
| "Too many attempts"                    | Wait 15 minutes                                                                                         |
| Code colouring or tidy-up not working  | Run `npm install`, restart, and refresh the page with `Ctrl + F5`                                       |
| Lost the encryption key                | Encrypted data cannot be recovered. Always back the key up                                              |

## 14. For developers

- **Stack:** Node.js, Express, Socket.IO (live chat), SQLite via `better-sqlite3`, plain JavaScript front end (no build step).
- **Libraries:** bcryptjs, helmet, express-rate-limit, multer, nodemailer, qrcode, prettier (code tidy-up, served from `node_modules` at `/vendor/prettier`), dotenv.
- **API areas:** `/api/auth`, `/api/account`, `/api/conversations`, `/api/blog`, `/api/status`, `/api/reels`, `/api/social`, `/api/feed`, `/api/jobs`.
- **Start:** `npm start` (or `npm run dev` to restart on changes). `npm run genkey` makes an encryption key.

## 15. Known limits

- One server only (SQLite file database).
- No moderator screen yet (job reports are saved in the `job_reports` table).
- No push notifications.
- Video length limits are checked in the browser, not on the server.
- Messages are not end-to-end encrypted.

## 16. License

Add a `LICENSE` file that matches how you want others to use this code. If you do not add one, all rights are reserved.
