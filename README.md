<<<<<<< Updated upstream
# Jules Autopilot (Go Primary Runtime)
=======
🛠️ ALPHA SOFTWARE UNDER CONSTRUCTION — Use at your own risk. Backwards compatibility not guaranteed.

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                     ██╗   ██╗███╗   ██╗██████╗ ███████╗██████╗              ║
║                     ██║   ██║████╗  ██║██╔══██╗██╔════╝██╔══██╗             ║
║                     ██║   ██║██╔██╗ ██║██║  ██║█████╗  ██████╔╝             ║
║                     ██║   ██║██║╚██╗██║██║  ██║██╔══╝  ██╔══██╗             ║
║                     ╚██████╔╝██║ ╚████║██████╔╝███████╗██║  ██║             ║
║                      ╚═════╝ ╚═╝  ╚═══╝╚═════╝ ╚══════╝╚═╝  ╚═╝             ║
║                                                                              ║
║                     ██████╗ ██████╗ ███╗   ██╗███████╗████████╗██████╗      ║
║                    ██╔════╝██╔═══██╗████╗  ██║██╔════╝╚══██╔══╝██╔══██╗     ║
║                    ██║     ██║   ██║██╔██╗ ██║███████╗   ██║   ██████╔╝     ║
║                    ██║     ██║   ██║██║╚██╗██║╚════██║   ██║   ██╔══██╗     ║
║                    ╚██████╗╚██████╔╝██║ ╚████║███████║   ██║   ██║  ██║     ║
║                     ╚═════╝ ╚═════╝ ╚═╝  ╚═══╝╚══════╝   ╚═╝   ╚═╝  ╚═╝     ║
║                                                                              ║
║                     █████╗ ██╗     ██████╗ ██╗  ██╗ █████╗                  ║
║                    ██╔══██╗██║     ██╔══██╗██║  ██║██╔══██╗                 ║
║                    ███████║██║     ██████╔╝███████║███████║                 ║
║                    ██╔══██║██║     ██╔═══╝ ██╔══██║██╔══██║                 ║
║                    ██║  ██║███████╗██║     ██║  ██║██║  ██║                 ║
║                    ╚═╝  ╚═╝╚══════╝╚═╝     ╚═╝  ╚═╝╚═╝  ╚═╝                 ║
║                                                                              ║
║                    ╔══════════════════════════════════════╗                  ║
║                    ║     ⚠️  ALPHA SOFTWARE  ⚠️           ║                  ║
║                    ║  EXPECT BREAKING CHANGES & BUGS     ║                  ║
║                    ║  NOT READY FOR PRODUCTION USE       ║                  ║
║                    ╚══════════════════════════════════════╝                  ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---
# EXTREME WIP ALPHA DEVELOPED "IN THE OPEN," DON'T BOTHER TRYING TO USE IT UNLESS YOU PLAN ON HACKING ON IT TO GET IT WORKING
>>>>>>> Stashed changes

> **The ultra-fast, autonomous command center for Google Jules.**

Jules Autopilot is a high-performance, minimalist orchestration platform for the Google Jules AI agent. It replaces slow official interfaces with a unified, real-time dashboard, powered by a robust Go backend runtime.

## 🚀 The Stack

This project has been pivoted to a Go-first architecture to ensure maximum performance, operational reliability, and zero friction:

- **Backend/Runtime:** [Go](https://go.dev) (High-performance API, WebSocket server, Scheduler, and Static SPA host)
- **Frontend:** [Vite](https://vitejs.dev) + [React 19](https://react.dev) (Pure SPA, no SSR overhead)
- **Database:** [GORM](https://gorm.io) + SQLite (Zero-config local persistence)
- **Queue & Automation:** Native Go task queue and RAG indexer
- **Styling:** [TailwindCSS v4](https://tailwindcss.com)

## 🛠️ Getting Started

### Prerequisites
- [Go 1.21+](https://go.dev) installed.
- [Node.js](https://nodejs.org) and [pnpm](https://pnpm.io) for frontend development.

### Installation
```bash
# Clone the repository
git clone https://github.com/your-repo/jules-autopilot.git
cd jules-autopilot

# Install frontend dependencies
pnpm install

# Build the frontend and shared packages
pnpm run build
```

### Running the Command Center
You can run the entire stack via the Go backend (which serves the built frontend):

1. **Start the Go Runtime:**
   ```bash
   cd backend-go
   go run main.go
   ```
   *The dashboard will be available at `http://localhost:8080`.*

2. **Frontend Dev Mode (Optional):**
   ```bash
   pnpm run dev
   ```

## 🏗️ Architecture

```
┌──────────────────────────────────────────┐
│          Browser (Vite SPA)              │
│  http://localhost:3006 (Dev)             │
│  http://localhost:8080 (Prod)
