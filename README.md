# Kidrove Workshop

Welcome to the **Kidrove Workshop** workspace. This repository is organized as a monorepo containing both the backend service engines and the user-facing frontend application.

---

## 📁 Repository Directory Tree

```text
kidrove-workshop/
├── api-server/                 # Node.js + TypeScript backend engine
│   ├── src/                    # Source code directory
│   │   ├── lib/
│   │   │   └── logger.ts       # Application logger configuration
│   │   ├── middlewares/        # Express middleware implementations
│   │   ├── routes/             # Express API routing layout
│   │   │   ├── enquiry.ts      # Enquiry intake & processing endpoints
│   │   │   ├── health.ts       # Heartbeat & uptime status check
│   │   │   └── index.ts        # Primary application router entrypoint
│   │   ├── app.ts              # Express application setup & configuration
│   │   └── index.ts            # Server bootstrap & initialization script
│   ├── build.mjs               # Custom compilation & build pipeline
│   ├── package.json            # Backend dependency and script manifests[cite: 2]
│   └── tsconfig.json           # TypeScript compilation configurations[cite: 2]
│
└── frontend/                   # UI Web Application workspace[cite: 2]
    ├── public/                 # Static graphical assets & global resources[cite: 2]
    ├── index.html              # Main application entry point document[cite: 2]
    ├── components.json         # Design token system & component mapping[cite: 2]
    └── package.json            # Frontend dependency and script manifests[cite: 2]
