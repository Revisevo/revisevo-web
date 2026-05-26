# revisevo-web

> Web frontend for the Revisevo platform.

Three portals in one codebase — the public hub for discovering workshops, the backoffice for workshop management and the client portal for booking and vehicle tracking.

## Portals

**Public Hub** — no authentication required
- Workshop discovery with map integration
- Workshop public page (services, team, ratings)
- Client and company registration

**Backoffice** — Company Admin and Manager
- Dashboard with real-time KPIs
- Favourites section — configurable shortcuts at the top
- Service order management
- Team and speciality management
- Parts inventory
- Booking management and approval
- Financial reports and analytics
- Data import

**Client Portal** — authenticated clients
- Book services without phone calls
- Real-time service status tracking
- Vehicle history and health reports
- Maintenance reminders
- Digital quote approval and signature
- Post-service ratings

## Stack

- React 18 · TypeScript · Vite
- Tailwind CSS · shadcn/ui
- TanStack Query — server state management
- Zustand — client state (auth, theme)
- React Router v6
- Axios with JWT interceptors
- Leaflet.js + OpenStreetMap — workshop map
- TanStack Virtual — virtualised long lists
- Recharts — financial charts

## Running Locally

### Prerequisites

- Node.js 20+
- API Gateway running on port 8080

### Setup

```bash
git clone https://github.com/Revisevo/revisevo-web
cd revisevo-web
cp .env.example .env
npm install
npm run dev
```

App runs at `http://localhost:3000`

### Environment Variables

```env
VITE_API_URL=http://localhost:8080
VITE_APP_ENV=development
```

## Building for Production

```bash
npm run build
```

Output in `dist/` — deploy to S3 + CloudFront.

## Running Tests

```bash
npm run test
```

## Project Structure

```
src/
├── api/          # Axios instances and API call functions
├── components/   # Shared UI components
├── features/     # Feature-based modules (auth, backoffice, hub, client)
├── hooks/        # Custom React hooks
├── pages/        # Route-level page components
├── store/        # Zustand stores
├── types/        # TypeScript type definitions
└── utils/        # Utility functions
```
