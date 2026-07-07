<div align="center">
  <h1>💻 DevOverflow</h1>
  <p>A Premium, Full-Stack Community Q&A Platform Powered by Next.js 15, React 19, Tailwind CSS v4, and AI</p>

  <div>
    <img src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logoColor=white&logo=typescript&color=3178C6" alt="typescript" />
    <img src="https://img.shields.io/badge/-Next_JS_15-black?style=for-the-badge&logoColor=white&logo=nextdotjs&color=000000" alt="nextdotjs" />
    <img src="https://img.shields.io/badge/-React_19-black?style=for-the-badge&logoColor=white&logo=react&color=61DAFB" alt="react" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS_v4-black?style=for-the-badge&logoColor=white&logo=tailwindcss&color=06B6D4" alt="tailwindcss" />
    <img src="https://img.shields.io/badge/-MongoDB-black?style=for-the-badge&logoColor=white&logo=mongodb&color=47A248" alt="mongodb" />
    <img src="https://img.shields.io/badge/-ShadCN_UI-black?style=for-the-badge&logoColor=white&logo=shadcnui&color=000000" alt="shadcnui" />
    <img src="https://img.shields.io/badge/-Vercel_AI_SDK-black?style=for-the-badge&logoColor=white&logo=vercel&color=000000" alt="vercel-ai-sdk" />
  </div>
</div>

---

## 📋 Table of Contents

1. 🤖 [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔋 [Key Features](#key-features)
4. 📂 [Project Structure](#project-structure)
5. 🤸 [Quick Start & Local Setup](#quick-start--local-setup)
6. 🌐 [Environment Variables](#environment-variables)
7. 📜 [Scripts](#scripts)

---

## 🤖 <a name="introduction">Introduction</a>

**DevOverflow** is a full-stack, community-driven Q&A platform inspired by StackOverflow, designed for developers to share knowledge, ask questions, write markdown-enriched answers, and earn reputation badges.

DevOverflow is built using **Next.js 15 (App Router)** and **React 19**, featuring a robust styling design system implemented with **Tailwind CSS v4** and **ShadCN UI**. Data management is handled by **MongoDB** with **Mongoose** modeling, including database transactions to ensure consistency across operations like upvoting, downvoting, and deleting posts. 

Additionally, the platform integrates **Vercel AI SDK** with **OpenAI (`gpt-4-turbo`)** to generate instant, context-aware answers to user questions, and incorporates a personalized **Recommendation Engine** based on user interaction histories.

---

## ⚙️ <a name="tech-stack">Tech Stack</a>

- **Framework:** Next.js 15.1.6 (App Router, Server Actions, Caching, Route Revalidation)
- **Frontend Core:** React 19 (Client/Server Components, `after` API callbacks)
- **Styling & Layout:** Tailwind CSS v4, Tailwind CSS Animate, Tailwind Typography, ShadCN UI
- **Language:** TypeScript
- **Database Layer:** MongoDB with Mongoose (Indexing, Transactions, Aggregation Pipelines)
- **Authentication:** Auth.js (NextAuth.js v5.0.0-beta) supporting Credentials (Email/Password), Google OAuth, and GitHub OAuth
- **Rich Text Editor:** MDXEditor (`@mdxeditor/editor` v3.21) with theme toggle (dark/light mode) and Syntax Highlighting (CodeMirror)
- **AI Integrations:** Vercel AI SDK (`ai`), `@ai-sdk/openai` (`gpt-4-turbo`)
- **Server Logging:** Pino & Pino-pretty (Production-ready logging framework)
- **Form Management:** React Hook Form & Zod Schema Validation

---

## 🔋 <a name="key-features">Key Features</a>

👉 **Secure Authentication:** Integrated Auth.js (NextAuth v5) supporting Credentials login as well as Google & GitHub OAuth.
  
👉 **Advanced Q&A Operations:** Full CRUD capability for Questions and Answers. Question deletion dynamically handles database cleanup (deleting related collections, tags, answers, votes, and reducing counts) using atomic MongoDB transactions.

👉 **Markdown Postings (MDXEditor):** Full-featured WYSIWYG MDX editor for asking and answering questions, with support for lists, tables, links, images, and live theme updates.

👉 **AI Answer Assistant:** Generates dynamic answers using OpenAI's `gpt-4-turbo` based on the question title, detailed content, and user-provided suggestions (validating the suggestion accuracy before prioritizing it).

👉 **Interactive Voting System:** Upvoting and downvoting on questions and answers, reflecting dynamically on authors' reputation scores.

👉 **Tag-Based Recommendations:** Home page personalized recommendation feed that queries questions containing tags matching the user's past interaction history.

👉 **Global Search:** Multi-model global search using MongoDB Regex queries to find relevant Questions, Answers, Tags, and Users instantly.

👉 **Localized Job Finder:** Leverages the JSearch API (RapidAPI) alongside location auto-detection (`ip-api.com`) to display matching jobs in the user's country, with tag-based technology icon mappings.

👉 **Gamification & Badges:** Awarding Gold, Silver, and Bronze badges dynamically based on:
  - **Question Count:** Bronze (10), Silver (50), Gold (100)
  - **Answer Count:** Bronze (10), Silver (50), Gold (100)
  - **Question Upvotes:** Bronze (10), Silver (50), Gold (100)
  - **Answer Upvotes:** Bronze (10), Silver (50), Gold (100)
  - **Total Views:** Bronze (1K), Silver (10K), Gold (100K)

---

## 📂 <a name="project-structure">Project Structure</a>

```
├── app                  # Next.js App Router folders
│   ├── (auth)           # Auth routes (sign-in / sign-up)
│   ├── (root)           # Main routes (Home, Collection, Community, Jobs, Profile, Tags)
│   ├── api              # Backend api endpoints (AI, OAuth Sign-In, Account, User)
│   ├── layout.tsx       # Root layout file
│   └── globals.css      # Core TailwindCSS v4 configurations and utilities
├── components           # Reusable UI & Feature components
│   ├── answers          # Answer lists and cards
│   ├── cards            # Question, User, Tag, and Job cards
│   ├── editor           # MDXEditor client wrapper
│   ├── forms            # Question, Answer, Auth, and Profile React Hook Forms
│   ├── navigation       # Sidebar & Top Navbar layouts
│   └── ui               # ShadCN primitive components
├── database             # Mongoose schemas and models
├── constants            # Sidebar links, themes, and badge criteria mappings
├── context              # React Context providers (NextThemes)
├── hooks                # Custom React hooks
├── lib                  # Utilities, core Server Actions, handlers
│   ├── actions          # Modular Server Actions (Question, Answer, Tag, User, Vote)
│   ├── handlers         # Middlewares (Action validation wrapper, error handling, fetch utility)
│   └── validations.ts   # Zod validation schemas
├── types                # TypeScript type definitions (.d.ts)
├── auth.ts              # NextAuth authentication config
└── middleware.ts        # NextAuth routing middleware
```

---

## 🤸 <a name="quick-start--local-setup">Quick Start & Local Setup</a>

Follow these instructions to set up and run the project locally.

### Prerequisites

Ensure you have the following installed:
- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/en) (v18.x or above recommended)
- [npm](https://www.npmjs.com/)

### 1. Clone the Repository
```bash
git clone https://github.com/nelsonhano/groung-ai-landing-page.git
cd dev-flow
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Setup Environment Variables
Create a `.env` file in the root directory and configure the variables as described in the [Environment Variables](#environment-variables) section below.

### 4. Running the Dev Server
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## 🌐 <a name="environment-variables">Environment Variables</a>

Here is the environment template needed to run the application. Add this configuration to your local `.env` file:

```env
# MongoDB Connection URI
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/devflow?retryWrites=true&w=majority

# Vercel AI SDK / OpenAI Key
OPENAI_API_KEY=your_openai_api_key

# RapidAPI Key (Used for JSearch Job Finder API)
NEXT_PUBLIC_RAPID_API_KEY=your_rapid_api_key

# NextAuth v5 Configurations
AUTH_SECRET=your_auth_secret_minimum_32_characters
NEXTAUTH_URL=http://localhost:3000

# Social Authentication Credentials
AUTH_GOOGLE_ID=your_google_client_id
AUTH_GOOGLE_SECRET=your_google_client_secret
AUTH_GITHUB_ID=your_github_client_id
AUTH_GITHUB_SECRET=your_github_client_secret

# Local API Base URL
NEXT_PUBLIC_API_BASE_URL=http://localhost:3000/api

# Logging Configurations (Optional)
LOG_LEVEL=info
```

---

## 📜 <a name="scripts">Scripts</a>

Below are the commands defined in the project's `package.json`:

* **`npm run dev`**: Starts the Next.js development server using the Turbopack builder (`next dev --turbo`).
* **`npm run build`**: Compiles the Next.js application for production.
* **`npm run start`**: Runs the compiled production build locally.
* **`npm run lint`**: Executes ESLint to check for code issues.
