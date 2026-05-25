# Local-First Productivity Dashboard

A powerful, local-first productivity tool built with React, Express, and Gemini AI.

## Features
- **Dashboard**: Overview of tasks, progress charts, and pending work.
- **Task Management**: Full CRUD for tasks with priority, deadline, and status.
- **AI Assistant**: Powered by Gemini to help you plan and prioritize.
- **Local Storage**: All data is stored in `data/tasks.json` on your PC.
- **Dark Mode**: Modern, high-contrast UI for focused work.

## Setup Instructions

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher)
- npm (comes with Node.js)

### 2. Installation
1. Download or clone this project.
2. Open your terminal in the project folder.
3. Run `npm install` to install dependencies.

### 3. Running Locally
1. Run `npm run dev` to start the development server.
2. Open your browser to `http://localhost:3000`.

### 4. Connecting Gemini AI
1. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Create a `.env` file in the root directory.
3. Add your key: `GEMINI_API_KEY=your_actual_key_here`.
4. Restart the server.

### 5. Auto-Start on Windows
To have the app open automatically when you turn on your PC:
1. Press `Win + R`, type `shell:startup`, and press Enter.
2. Create a new shortcut in this folder.
3. For the location, enter: `cmd /c "cd /d C:\path\to\your\project && npm run dev"` (Replace with your actual project path).
4. To automatically open the browser, you can add another line or use a script like `start http://localhost:3000`.

### 6. Convert into .exe (Optional)
To package this as a standalone Windows application:
1. Install Electron: `npm install --save-dev electron electron-builder`.
2. Configure `main.js` for Electron to load `http://localhost:3000`.
3. Use `electron-builder` to package it.
*(Detailed Electron setup requires additional configuration files not included in this web preview).*

## Tech Stack
- **Frontend**: React, Tailwind CSS, Recharts, Lucide Icons, Motion.
- **Backend**: Node.js, Express.
- **AI**: Google Gemini API.
- **Storage**: Local JSON File.
