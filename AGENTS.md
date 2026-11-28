# Clarity - Mindful Cognitive Journaling & Reflection App

**Clarity** is a full-stack mindful cognitive journaling web application designed to help users record daily thoughts, identify unhelpful thinking patterns (cognitive distortions), and build healthier self-reflection habits. Unlike plain note-taking apps, Clarity pairs a calm writing and voice-enabled workspace with automated cognitive pattern feedback, Socratic reflection prompts, visual growth analytics, and quick-access crisis support.


## What It Does

1. **Captures Thoughts Effortlessly:** Users can type freely or use built-in **Voice Typing** (Web Speech API) to dictate journal entries in real time.
2. **Analyzes Thinking Patterns:** Each submitted entry is analyzed to generate a **Clarity Score (0–100)**, detect potential cognitive distortions (such as *Catastrophizing*, *Overthinking*, *Overgeneralization*, or *Balanced Perspective*), and produce a tailored **Socratic Reflection Prompt**.
3. **Encourages Guided Self-Reflection:** Users can listen to prompts via **Text-to-Speech**, write and save follow-up reflection replies, and revisit past entries in a searchable history view.
4. **Tracks Emotional & Cognitive Trends:** A **Growth Analytics** dashboard aggregates entries to display average clarity scores, recurring thought pattern frequencies, and chronological SVG trend charts.
5. **Provides Accessible Crisis Support:** Users can customize emergency contact details in Settings, linked directly to an always-accessible **Emergency Support** modal.


## Main Features

- **Journal Workspace:** Distraction-free writing area with live **Voice-to-Text** dictation, instant clarity scoring, and **Read Aloud (Text-to-Speech)** support for Socratic prompts.
- **Socratic History & Reflections:** Review past journal entries alongside detected distortions and save personal responses to reflection prompts.
- **Growth Analytics Dashboard:** Interactive visual breakdown of total entries, average clarity score, cognitive pattern frequency bars, and chronological trend lines.
- **Emergency Support Modal:** Customizable crisis helpline/text settings synced with a one-click Emergency Support modal.
- **User Authentication & Profile Management:** Secure registration, login, JWT-based session handling, password encryption (`bcrypt`), and profile customization.


## Technologies Used

### Frontend
- **React 19** & **React DOM 19** — Component-based UI architecture and state management (`AppContext`)
- **Vite 8** — Fast frontend build tool and development server
- **Tailwind CSS v4** (`@tailwindcss/vite`) — Utility-first styling and responsive design
- **Lucide React** — Clean, minimalist iconography
- **Web Speech API** (`SpeechRecognition` & `speechSynthesis`) — Voice-to-text dictation and text-to-speech playback

### Backend & Database
- **Node.js** & **Express.js** — RESTful API server
- **MySQL** — Relational database for users, journal entries, distortions, and reflections
- **Prisma ORM** — Type-safe database schema, migrations, and cascading relational queries
- **JWT (`jsonwebtoken`) & `bcrypt`** — Authentication and secure password hashing


## Development Server

A Vite development server is **already running** on `$PORT` (default 8443). You don't need to start it manually.

- Preview URL: The user can access the running app through the preview panel
- Hot reload: Changes to source files are reflected immediately

## Project Structure

This is the canonical project structure. Start with task-relevant files below. Only follow imports or inspect other files when required, when a documented path is missing, or when the repository contradicts this guide.

- `src/main.tsx` - React entrypoint; imports `src/index.css` and mounts `src/App.tsx` into the `#root` element
- `src/App.tsx` - Primary application component and the usual starting point for UI work
- `src/index.css` - Global CSS entrypoint and Tailwind CSS v4 import
- `index.html` - Vite HTML shell containing the `#root` element and loading `src/main.tsx`
- `package.json` - Project dependencies and the Vite build, development, preview, and formatting scripts
- `vite.config.ts` - Vite configuration with React, Tailwind CSS v4, and Figma Make plugins plus the `@` alias for `src`
- `.mise.toml` - Toolchain versions for Node.js and pnpm

## Dependencies

- Runtime: React 19 and React DOM 19
- Styling: Tailwind CSS v4 with the `@tailwindcss/vite` plugin
- Build tooling: Vite 8, TypeScript 5.7, and `@vitejs/plugin-react`
- Formatting: oxfmt

## Styling

This project uses **Tailwind CSS v4** through the `@tailwindcss/vite` plugin configured in `vite.config.ts`. `src/index.css` imports Tailwind with `@import 'tailwindcss';`. Use Tailwind utility classes directly in JSX and put global CSS or Tailwind v4 theme customization in `src/index.css`. This scaffold does not need a Tailwind config file or PostCSS config.

`src/main.tsx` imports `src/index.css`, so global font wiring belongs in `src/index.css`. Keep CSS `@import` statements first, then add any `@font-face` rules and font-family defaults there.

## Code quality

- Use double quotes for strings containing apostrophes (`"We're here to help"`), or escape them in single-quoted strings. An unescaped apostrophe in a single-quoted string breaks the build.
- Ensure JSX tags are closed and braces are balanced.
- Export components as default exports.
