# Complete Dashboard Recreation Prompt

Create a complete Next.js 16 dashboard application with the following specifications:

## Tech Stack

- **Framework**: Next.js 16.1.1 with App Router
- **React**: 19.2.3
- **TypeScript**: 5.x
- **Authentication**: Neon Auth (@neondatabase/auth ^0.1.0-beta.20)
- **Database**: Neon Serverless (@neondatabase/serverless ^1.0.2) - optional connection
- **Styling**: Tailwind CSS v4 (@tailwindcss/postcss ^4)
- **Charts**: Recharts (^2.12.0)
- **UI Components**: Custom components with shadcn/ui style (Radix UI primitives)
- **Fonts**: Geist Sans and Geist Mono from Next.js
- **Date handling**: date-fns (^3.0.0)
- **Icons**: lucide-react (^0.469.0)

## Project Structure

```
/
├── app/
│   ├── api/
│   │   ├── auth/
│   │   │   └── [...path]/
│   │   │       └── route.ts
│   │   └── metrics/
│   │       └── route.ts
│   ├── auth/
│   │   └── [path]/
│   │       └── page.tsx
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── charts/
│   │   ├── TotalUsersChart.tsx
│   │   ├── NewUsersChart.tsx
│   │   ├── WeeklyActiveUsersChart.tsx
│   │   ├── TotalPaymentsChart.tsx
│   │   ├── TotalAmountChart.tsx
│   │   └── CommetRevenueChart.tsx
│   ├── ui/
│   │   ├── card.tsx
│   │   └── chart.tsx
│   ├── Dashboard.tsx
│   ├── MetricCard.tsx
│   ├── PeriodSelector.tsx
│   └── EmailDomainGuard.tsx
├── lib/
│   ├── auth/
│   │   ├── client.ts
│   │   └── server.ts
│   ├── db/
│   │   ├── index.ts
│   │   └── mock-data.ts
│   └── utils.ts
├── components.json
├── next.config.ts
├── package.json
├── postcss.config.mjs
└── tsconfig.json
```

## Package.json Dependencies

```json
{
  "name": "dashboard-commet",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "@neondatabase/auth": "^0.1.0-beta.20",
    "@neondatabase/serverless": "^1.0.2",
    "@radix-ui/react-select": "^2.1.0",
    "clsx": "^2.1.0",
    "date-fns": "^3.0.0",
    "lucide-react": "^0.469.0",
    "next": "16.1.1",
    "react": "19.2.3",
    "react-dom": "19.2.3",
    "recharts": "^2.12.0",
    "tailwind-merge": "^2.2.0"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "16.1.1",
    "tailwindcss": "^4",
    "typescript": "^5"
  }
}
```

## Configuration Files

### tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "react-jsx",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts",
    ".next/dev/types/**/*.ts",
    "**/*.mts"
  ],
  "exclude": ["node_modules"]
}
```

### next.config.ts
```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* config options here */
};

export default nextConfig;
```

### postcss.config.mjs
```javascript
const config = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};

export default config;
```

### components.json
```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "new-york",
  "rsc": true,
  "tsx": true,
  "tailwind": {
    "config": "",
    "css": "app/globals.css",
    "baseColor": "zinc",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/hooks"
  }
}
```

## Styling System

### app/globals.css
Use Tailwind CSS v4 with CSS variables for theming. The design uses a zinc color scheme with full dark mode support. Key features:

- CSS variables for colors (background, foreground, card, border, etc.)
- Dark mode support with `.dark` class
- Chart colors defined in CSS variables (--chart-1 through --chart-6)
- Font variables for Geist Sans and Geist Mono
- Neon Auth UI styles imported: `@import "@neondatabase/auth/ui/tailwind";`

The color scheme:
- Light mode: White backgrounds, zinc-900 text, zinc borders
- Dark mode: Black/zinc-900 backgrounds, zinc-50 text, zinc-800 borders
- Cards: White in light mode, zinc-900 in dark mode
- Charts: White (#ffffff) stroke and fill colors

All charts use white (#ffffff) color with gradient fills (from 80% opacity to 10% opacity).

## Authentication Setup

### Environment Variables Required
```env
NEON_AUTH_BASE_URL=https://your-neon-auth-instance.neonauth.us-east-1.aws.neon.tech/neondb/auth
DATABASE_URL=postgresql://user:password@hostname/database?sslmode=require
```

**Note**: DATABASE_URL is optional. If not provided, the app will use mock data.

### lib/auth/client.ts
```typescript
'use client';

import { createAuthClient } from '@neondatabase/auth/next';

export const authClient = createAuthClient();
```

### lib/auth/server.ts
```typescript
'use server';

import { createAuthServer } from '@neondatabase/auth/next/server';

export const authServer = createAuthServer();
```

### app/api/auth/[...path]/route.ts
```typescript
import { authApiHandler } from '@neondatabase/auth/next/server';

export const { GET, POST } = authApiHandler();
```

### app/auth/[path]/page.tsx
```typescript
import { AuthView } from '@neondatabase/auth/react';

export const dynamicParams = false;

export default async function AuthPage({ params }: { params: Promise<{ path: string }> }) {
  const { path } = await params;

  return (
    <main className="container mx-auto flex grow flex-col items-center justify-center gap-3 self-center p-4 md:p-6">
      <AuthView path={path} />
    </main>
  );
}
```

## Database Connection (Optional)

### lib/db/index.ts
The database connection should be optional. If DATABASE_URL is not set, return null and the API will use mock data:

```typescript
import { neon } from "@neondatabase/serverless";

let sql: ReturnType<typeof neon> | null = null;

if (process.env.DATABASE_URL) {
  try {
    sql = neon(process.env.DATABASE_URL);
  } catch (error) {
    console.warn("Error inicializando conexión a la base de datos:", error);
  }
}

export { sql };
```

## Mock Data System

Create a comprehensive mock data system in `lib/db/mock-data.ts` that generates realistic time series data. The system should:

1. Generate base metrics (total users, payments, amounts)
2. Calculate derived metrics (new users based on period, weekly active users, revenue)
3. Generate time series data with appropriate granularity:
   - 7 days: daily aggregation
   - 30 days: weekly aggregation  
   - 90 days: monthly aggregation
4. Use date-fns for date manipulation and formatting
5. Return data in the same format as the database queries

Mock data should include:
- Total users (accumulative, daily)
- New users (period-based aggregation)
- Weekly active users (weekly)
- Total payments (accumulative, daily)
- Total amount (weekly)
- Revenue (period-based aggregation)

All currency values should be in ARS (Argentine Pesos) format.

## API Route: /api/metrics

### app/api/metrics/route.ts
The metrics API route should:

1. Accept a `period` query parameter (7, 30, or 90 days)
2. Try to connect to database if DATABASE_URL is set
3. Fall back to mock data if database is unavailable or not configured
4. Return metrics with the following structure:
   ```typescript
   {
     totalUsers: number;
     newUsers: number;
     weeklyActiveUsers: number;
     totalPayments: number;
     totalAmount: string; // decimal as string
     commetRevenue: string; // decimal as string
     period: number;
     timeSeries?: {
       totalUsers: Array<{ date: string; value: number }>;
       newUsers: Array<{ date: string; value: number }>;
       weeklyActiveUsers: Array<{ date: string; value: number }>;
       totalPayments: Array<{ date: string; value: number }>;
       totalAmount: Array<{ date: string; value: number }>;
       commetRevenue: Array<{ date: string; value: number }>;
     };
     isMock?: boolean;
   }
   ```

If using a database, it should query tables:

-   Complete with your tables and colummns


The API should be marked as `export const dynamic = "force-dynamic";`

## Layout and Root Structure

### app/layout.tsx
- Use Geist Sans and Geist Mono fonts
- Wrap everything in NeonAuthUIProvider with emailOTP enabled
- Add a header with UserButton component in the top right
- Set metadata: title "Dashboard Commet", description "Dashboard de métricas Commet"
- Use Spanish locale (`lang="es"`)
- Apply dark mode support classes

### app/page.tsx
- Server component that checks authentication using `neonAuth()` from `@neondatabase/auth/next/server`
- Redirect to `/auth/sign-in` if no session
- Check email domain (ends with "@commet.co") - redirect to sign-out if not
- Wrap Dashboard component in EmailDomainGuard
- Import and render the Dashboard component

## Components

### components/Dashboard.tsx
Main dashboard component (client component):
- State management for period (7, 30, 90 days) and metrics
- Fetch metrics from `/api/metrics?period=${period}`
- Display loading spinner while fetching
- Display error message if fetch fails
- Render 6 MetricCard components in a responsive grid (1 col mobile, 2 col tablet, 3 col desktop)
- Render 6 chart components in a responsive grid (1 col mobile, 2 col desktop)
- Show "Datos Mock" badge if `metrics.isMock` is true
- Include period selector and sign out button in header
- Format numbers using Spanish locale (es-AR)
- Format currency in USD (Argentine Pesos)

### components/MetricCard.tsx
Card component displaying a metric:
- Title, value, and optional description
- White background in light mode, zinc-900 in dark mode
- Border and shadow effects
- Hover effects (shadow increase)
- Optional icon support (not used in current implementation but structure exists)

### components/PeriodSelector.tsx
Dropdown selector for time periods:
- Options: "Últimos 7 días", "Últimos 30 días", "Últimos 90 días"
- Values: 7, 30, 90
- Styled select element with dark mode support

### components/EmailDomainGuard.tsx
Client component that:
- Uses `authClient.useSession()` to get current user
- Checks if email ends with "@commet.co"
- Signs out and redirects if email doesn't match
- Returns null (doesn't render children) if email doesn't match

### components/ui/card.tsx
shadcn/ui style card components:
- Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter
- Uses CSS variables for theming
- Uses `cn` utility for className merging

### components/ui/chart.tsx
Chart wrapper components for Recharts:
- ChartContainer with config support
- ChartTooltip and ChartTooltipContent
- ChartLegend and ChartLegendContent
- Supports dark mode via CSS variables
- Custom styling for Recharts elements

### Chart Components (components/charts/*.tsx)
All charts follow the same pattern:
- Use AreaChart from Recharts
- White (#ffffff) stroke color
- Gradient fill (linearGradient from 80% opacity to 10% opacity)
- Card wrapper with title and description
- XAxis with date formatting (Spanish locale)
- YAxis with number/currency formatting
- Custom tooltips with Spanish date formatting
- Natural curve type for smooth lines
- Height: 250px

Charts to create:
1. **TotalUsersChart**: Accumulative total users (daily)
2. **NewUsersChart**: New users with period-based aggregation and date formatting
3. **WeeklyActiveUsersChart**: Weekly active users (weekly)
4. **TotalPaymentsChart**: Accumulative total payments (daily)
5. **TotalAmountChart**: Total payment amounts (weekly) with currency formatting
6. **CommetRevenueChart**: Revenue chart with period-based aggregation and currency formatting

All charts use the same white color scheme and gradient fills.

## Utility Functions

### lib/utils.ts
```typescript
import { clsx, type ClassValue } from "clsx"
import { twMerge } from "tailwind-merge"

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

## Key Design Features

1. **Color Scheme**: Zinc-based with white charts
2. **Typography**: Geist Sans (sans-serif), Geist Mono (monospace for numbers)
3. **Locale**: Spanish (es-AR) for dates and numbers
4. **Currency**: Argentine Pesos (ARS)
5. **Dark Mode**: Full support via CSS variables and `.dark` class
6. **Responsive**: Mobile-first, grid layouts adapt to screen size
7. **Loading States**: Spinner with message
8. **Error States**: Error card with message
9. **Mock Data Indicator**: Badge showing when using mock data
10. **Authentication**: Email domain restriction (@commet.co)

## Implementation Notes

1. **Database Schema**: The app expects these tables if using a real database:
   - Complete with your tables and colummns

2. **Email Domain Restriction**: Hardcoded to "@commet.co" - can be made configurable

3. **Period Aggregation Logic**:
   - 7 days: Daily aggregation
   - 30 days: Weekly aggregation  
   - 90 days: Monthly aggregation

4. **Currency Formatting**: All currency values formatted as USD with 2 decimal places for display, but stored as strings to maintain precision

5. **Time Series Data**: 
   - Accumulative metrics (total users, total payments) show daily data from start
   - Period-based metrics (new users, revenue) aggregate based on selected period
   - Weekly metrics (WAU, total amount) show last 12 weeks

6. **Error Handling**: Gracefully falls back to mock data on any database error

## Testing the Implementation

After creating the dashboard:

1. Install dependencies: `pnpm install` (or npm/yarn)
2. Set up environment variables (NEON_AUTH_BASE_URL, optional DATABASE_URL)
3. Run dev server: `pnpm dev`
4. Navigate to the app - should redirect to sign-in if not authenticated
5. Dashboard should load with metrics (mock data if no DATABASE_URL)
6. Test period selector - should update charts
7. Test dark mode (if browser/system supports it)
8. Verify all 6 metric cards display
9. Verify all 6 charts render correctly

The dashboard should work completely with mock data, making it easy for users to get started and then connect their own database later.
