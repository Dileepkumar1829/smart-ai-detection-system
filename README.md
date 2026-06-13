SentinelAI — AI Fraud Detection System
A full-stack, real-time fraud detection platform with AI risk scoring, transaction monitoring, alert management, detection rules, and a live transaction simulator. Built with a dark operations-room UI and INR (₹) currency throughout.

Unsupported image

Features
Dashboard — live stats: total transactions, flagged count, fraud rate, high-risk transactions, active alerts
Transaction Monitor — paginated list with search, status filters, risk score badges, and per-transaction detail view
Alerts — auto-generated fraud alerts with severity levels (low / medium / high / critical), investigator assignment, and status tracking
Detection Rules — configurable rule engine (amount thresholds, merchant categories, location flags) with enable/disable toggles
Analytics — fraud trend charts and merchant risk breakdowns
Transaction Simulator — two modes:
Transaction Builder — fill in merchant, amount, location and fire a test transaction to see the AI score it live
Statement Analyzer — paste any raw bank SMS or notification (HDFC, SBI, ICICI, UPI, etc.) and the AI parses and scores it instantly
User Auth — Clerk-powered login with Google OAuth, custom dark-themed sign-in/sign-up pages, and per-user sessions
Tech Stack
Layer	Technology
Frontend	React 19, Vite 7, TypeScript, Tailwind CSS v4, shadcn/ui, Wouter
Backend	Express 5, Node.js 24, TypeScript
Database	PostgreSQL + Drizzle ORM
Auth	Clerk (white-label, proxy mode)
API Contract	OpenAPI 3.1 → Orval codegen (React Query hooks + Zod schemas)
Monorepo	pnpm workspaces
Project Structure
├── artifacts/
│   ├── fraud-detection/       # React + Vite frontend (port from $PORT)
│   └── api-server/            # Express 5 API server (port 8080)
├── lib/
│   ├── db/                    # Drizzle ORM schema + migrations
│   ├── api-spec/              # OpenAPI spec (source of truth)
│   ├── api-zod/               # Generated Zod schemas
│   └── api-client-react/      # Generated React Query hooks
└── scripts/                   # Utility scripts (seed, etc.)

Getting Started
Prerequisites
Node.js 24+
pnpm 10+
PostgreSQL database
1. Clone the repo
git clone https://github.com/YOUR_USERNAME/sentinelai.git
cd sentinelai

2. Install dependencies
pnpm install

3. Set environment variables
Create a .env file in the root (or set these in your environment):

# PostgreSQL connection string
DATABASE_URL=postgresql://user:password@localhost:5432/sentinelai
# Clerk Auth — get these from https://clerk.com
CLERK_SECRET_KEY=sk_test_...
CLERK_PUBLISHABLE_KEY=pk_test_...
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
# Session secret (any random string)
SESSION_SECRET=your-random-secret-here

On Replit, all secrets are managed in the Secrets panel — never commit .env to Git.

4. Push the database schema
pnpm --filter @workspace/db run push

5. Seed sample data (optional)
pnpm --filter @workspace/scripts run seed

This inserts 40 transactions, 7 alerts, and 6 detection rules so the dashboard has data to display.

6. Run the API server
pnpm --filter @workspace/api-server run dev

Server starts on port 8080 and serves all routes under /api.

7. Run the frontend
PORT=3000 BASE_PATH=/ pnpm --filter @workspace/fraud-detection run dev

Open http://localhost:3000.

API Routes
Method	Path	Description
GET	/api/healthz	Health check
GET	/api/transactions	List transactions (filter by status, search)
POST	/api/transactions	Create / simulate a transaction
GET	/api/transactions/stats	Summary statistics
GET	/api/transactions/:id	Transaction detail
PATCH	/api/transactions/:id/review	Approve / decline / flag
POST	/api/transactions/:id/analyze	Run AI deep analysis
POST	/api/transactions/analyze-statement	Parse & analyze a raw bank statement
GET	/api/alerts	List alerts
GET	/api/alerts/summary	Alert counts by severity/status
GET	/api/alerts/:id	Alert detail
PATCH	/api/alerts/:id	Update alert status / assignee
GET	/api/rules	List detection rules
POST	/api/rules	Create a rule
PATCH	/api/rules/:id	Update a rule
DELETE	/api/rules/:id	Delete a rule
GET	/api/analytics/fraud-trends	Fraud trend data
GET	/api/analytics/merchant-fraud	Merchant risk breakdown
Codegen
The API contract lives in lib/api-spec/openapi.yaml. After editing the spec, regenerate TypeScript types, Zod schemas, and React Query hooks:

pnpm --filter @workspace/api-spec run codegen

Database Schema
Three tables managed by Drizzle ORM:

transactions — amount, merchant, category, location, card last 4, risk score (0–100), status, flag reasons, AI summary
alerts — linked to a transaction, severity, status, assigned analyst
rules — configurable detection rules with conditions (field / operator / value) and enable toggle
Risk Scoring
The AI risk engine scores each transaction 0–100 based on:

Amount — large amounts (+25–40 pts)
Merchant category — crypto, casino, gambling, forex, wire transfer (+30 pts)
Location — high-risk geographies (+25 pts)
Randomised anomaly — simulates ML model variance (+0–15 pts)
Transactions scoring ≥ 70 are automatically flagged and generate an alert.

Statement Analyzer
Accepts raw Indian bank SMS / UPI notification text and extracts:

Amount (handles Rs., ₹, INR formats with commas)
Transaction type (debit / credit / unknown)
Merchant or payee (handles at, to, VPA/UPI IDs)
Card last 4 digits
Account number last 4
Transaction date
Available balance
Then runs the same fraud scoring pipeline and returns a full AI analysis.

Auth
Authentication is handled by Clerk in proxy mode:

Sign-in and sign-up pages are fully custom-themed to match the dark UI
Google OAuth is enabled by default
All app routes (/dashboard, /transactions, /alerts, etc.) require a signed-in session
The home route (/) is public and shows a landing page; signed-in users are redirected to /dashboard
Sign-out redirects back to the landing page
Deployment
The project is designed to deploy on Replit. Click Deploy in the Replit workspace to publish. The proxy, HTTPS, and environment variables are handled automatically.

For other platforms, build the frontend and serve the API separately:

# Build frontend
BASE_PATH=/ pnpm --filter @workspace/fraud-detection run build
# Build API
pnpm --filter @workspace/api-server run build
node artifacts/api-server/dist/index.mjs

License
MIT
