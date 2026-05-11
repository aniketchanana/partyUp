# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## ⚙️ Development Commands

The project uses a standard Next.js setup, and most development tasks can be handled via `npm run dev` or testing tools.

**Development Cycle:**
- **Run Dev Server:** To start the application locally: `npm run dev`.
- **Linting & Formatting:** To check for code style issues and format: `npm run lint`.
- **Testing:**
    - **Run all tests:** `npm test` (This runs Vitest/Jest setup).
    - **Run a single component test:** `vitest run <path/to/component.test.{js,jsx,ts,tsx}>`

**Deployment:**
- For production builds: `npm run build`. The output should be reviewed in the `.next` directory before deployment.

## 🏗️ Architecture Overview (The Big Picture)

This application is structured as a modern Next.js application using the App Router and follows a clean separation of concerns, leveraging Firebase for backend services.

**1. Core Technologies:**
- **Frontend/Framework:** Next.js (App Router), React.
- **Styling:** Tailwind CSS with `shadcn/ui` components for consistent design.
- **Backend & Database:** Firebase Authentication and Cloud Firestore.
- **Animation:** Uses `framer-motion` (as noted in the README) for all animated elements, ensuring visual consistency across templates and components.

**2. Directory Structure & Responsibilities:**

*   **`src/app/`**: Contains the core application structure (`layout.tsx`, root pages like `/`, `/dashboard`). This handles routing logic and overall layout management.
    *   `/dashboard`: The primary area for hosts to manage their invites, track RSVPs, and create new events.
    *   `/invite/[id]`: The public-facing page viewed by guests, which is isolated from the main application flow.

*   **`src/components/`**: This directory holds reusable UI components:
    *   `ui/`: Basic atomic components (e.g., `button`, `card`, `input`). These are designed to be highly reusable with Tailwind CSS/shadcn primitives.
    *   `dashboard/`: Components specific to the host dashboard (e.g., invite list).
    *   `guest/`: Components used on the public-facing guest view (e.g., gift selector, RSVP dialog).
    *   `invite-creation/`: Logic for building an invitation template step-by-step.
    *   `templates/`: The core animation and rendering logic for various event types (Birthday, Marriage, etc.). These components combine the UI primitives with `framer-motion`.

*   **`src/lib/`**: Utility layer, containing business logic and service integrations:
    *   `firebase.ts`: Contains the main Firebase client setup and initialization. **All database interactions should pass through functions defined here or related files to maintain centralized logging and security.**
    *   `auth-context.tsx`: Manages user authentication state across the application using React Context, ensuring protected routes work correctly.
    *   `firestore/`: Contains specific service wrappers for data access (e.g., `invites.ts`, `rsvps.ts`). **All reads and writes to Firestore must utilize these modules.**

**3. Data Flow & Workflow:**
- **Authentication**: Handled by `src/lib/auth-context.tsx` and secured with Firebase Auth rules on the backend. Only authenticated users can access `/dashboard`.
- **Invite Creation (Host)**: The multi-step process in `/dashboard/create` uses components from `src/components/invite-creation` to gather details, which are then saved via write functions in `src/lib/firestore/invites.ts`.
- **Guest Experience**: Guests interact with the public page (`/invite/[id]`), reading data directly from Firestore but without authentication constraints (as per rules 36 and 41).

## 💡 Key Areas for Development Focus

*   **Security:** All user interactions that modify data (creating invites, updating RSVPs) must respect Firebase security rules. Always check if the requesting user's UID matches the resource owner ID (`resource.data.hostId`).
*   **Animation Logic:** The primary animation library is **Framer Motion**. Be mindful of its usage in `src/components/templates/*` components to maintain the visual fidelity of the templates.
*   **State Management:** For complex, multi-step flows (like invite creation), state should be managed either locally via React hooks or by centralizing logic within specific service wrappers in `src/lib/firestore/`.

This structure aims for clear separation: UI components are dumb, business logic resides in `src/lib/`, and routing/layout is in `src/app/` files.
"