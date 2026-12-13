# LostNFound | Web Application Platform

**Backend / API Developer — Grade A**

LostNFound is a full-stack web application that helps users report, track, and find lost items within a community. Users can create posts for lost and found items, leave comments for updates, and use moderation tools to maintain community guidelines.

## My Contributions (Backend / API)

- **Node.js/Express REST APIs** for the platform's core resources.
- **Post module** — the endpoints behind creating and managing lost-and-found posts.
- **Multer multi-image upload with security validation** — file-type and upload checks so post photos are handled safely.
- **JWT authentication** for secure user sessions.
- **SQLite with better-sqlite3** as the database layer.

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, Radix UI
- **Backend:** Node.js, Express.js
- **Database:** SQLite (via `better-sqlite3`)
- **Auth & uploads:** JWT, Multer

## Requirements

- **Node.js** 18.x or higher
- **Package manager:** npm (comes with Node.js), pnpm, or yarn

## Setup

1. **Clone the repository** and navigate into the project directory:

   ```bash
   git clone https://github.com/WONG-HoYin/LostNFound.git
   cd LostNFound
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Configure environment variables:** create a `.env` file in the project root:

   ```env
   PORT=3000
   # Add other required secrets here
   ```

4. **Run the development server:**

   ```bash
   npm run dev
   ```

   Then access the application at `http://localhost:3000` (or the port you specified).

5. **Build for production (optional):**

   ```bash
   npm run build
   ```
