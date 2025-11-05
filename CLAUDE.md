# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AAGATE (Agentic AI Governance Assurance & Trust Engine) is an OWASP AIVSS project providing governance, assurance, and security monitoring for Agentic AI systems. Built with Next.js 15, React 18, and Google Genkit AI.

## Development Commands

### Start Development
```bash
npm run dev           # Start Next.js on http://localhost:9002
npm run genkit:watch  # Start Genkit dev server on http://localhost:4000
```
Run both commands in separate terminals for full development environment.

### Build & Quality
```bash
npm run build         # Production build
npm run typecheck     # TypeScript type checking
npm run lint          # ESLint checks
```

### Environment Setup
Required `.env` file:
```
GEMINI_API_KEY=your_google_ai_api_key_here
```

## Architecture

### Core Technologies
- **Frontend**: Next.js 15 App Router, React 18, TypeScript
- **UI**: ShadCN UI components, Tailwind CSS, Radix UI primitives
- **AI/Backend**: Google Genkit with Gemini 2.0 Flash model
- **Data**: Mock data in `src/lib/mock-data.ts` (no database yet)

### Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── page.tsx           # Dashboard overview
│   ├── agent/[id]/        # Agent detail view
│   ├── anomaly-detection/ # AI-powered anomaly detection
│   ├── policies/          # Policy management (Rego)
│   ├── shadow-monitor/    # Config drift detection
│   └── violation-analysis/# Policy violation analysis
├── ai/
│   ├── genkit.ts          # Genkit AI configuration
│   └── flows/             # AI flow definitions
│       ├── detect-agent-anomalies.ts
│       └── analyze-policy-violation.ts
├── actions/               # Server Actions for AI flows
│   ├── anomaly.ts
│   └── violation.ts
├── components/
│   ├── ui/               # ShadCN UI components
│   └── [custom]/         # Dashboard layout, charts, headers
└── lib/
    ├── types.ts          # TypeScript type definitions
    ├── mock-data.ts      # Agent and policy mock data
    └── utils.ts          # Utility functions
```

### Key Architectural Patterns

#### 1. Genkit AI Flow Pattern
AI capabilities are implemented as **Genkit flows** with structured input/output schemas:
- **Flow Definition**: `src/ai/flows/*.ts` - AI logic with Zod schemas
- **Server Action**: `src/actions/*.ts` - Wraps flow for frontend consumption
- **Frontend**: Calls server action, no direct AI access

Example flow structure:
```typescript
// Flow defines input/output schemas, prompt, and logic
const flow = ai.defineFlow({ inputSchema, outputSchema }, async (input) => {
  const { output } = await prompt(input);
  return output;
});

// Server Action wraps flow with error handling
export async function action(input) {
  try {
    return { success: true, data: await flow(input) };
  } catch (error) {
    return { success: false, error: error.message };
  }
}
```

#### 2. Data Model
Core types in `src/lib/types.ts`:
- **Agent**: AI agent metadata, status, risk scores, logs, associated policies
- **Policy**: Rego-based security policies mapped to NIST AI RMF controls
- **RiskHistory**: Time-series risk score data for trending
- **AgentLog**: Structured logging (INFO/WARN/ERROR)

Mock data in `src/lib/mock-data.ts` provides realistic test data for all features.

#### 3. Server Components & Server Actions
- Pages use **React Server Components** by default
- Data mutations through **Server Actions** (`'use server'` directive)
- Client interactivity with `'use client'` only when needed
- Path alias `@/*` maps to `src/*`

#### 4. UI Component System
- Base components from ShadCN UI in `src/components/ui/`
- Custom components for domain logic (charts, layouts)
- Tailwind classes with `cn()` utility for conditional styling
- Dark theme with colors: Dark Blue (#2E3148), Very Dark Blue (#1E2032), Teal accent (#45B8AC)

## Feature Implementation Patterns

### Adding New AI Analysis Features
1. Create Genkit flow in `src/ai/flows/[feature].ts` with input/output schemas
2. Create server action in `src/actions/[feature].ts` to wrap flow
3. Create page in `src/app/[feature]/page.tsx` consuming the action
4. Add navigation link in `src/components/dashboard-layout.tsx`

### Adding New Agent Monitoring Features
1. Extend `Agent` type in `src/lib/types.ts` with new fields
2. Update mock data in `src/lib/mock-data.ts` with sample values
3. Create or modify page components to display new data
4. Consider adding risk score calculation if relevant

### Adding New Policy Types
1. Add policy to `policies` array in `src/lib/mock-data.ts`
2. Include Rego code in `regoCode` field
3. Map to NIST AI RMF control in `control` field
4. Update agent's `policies` array to reference by ID

## Important Conventions

### AI Flow Development
- All Genkit flows must be in `src/ai/flows/` with `'use server'` directive
- Use Zod schemas for structured input/output validation
- Export typed functions and their input/output types
- Wrap flows in server actions for error handling
- Genkit dev server on port 4000 provides flow testing UI

### Type Safety
- All components should use TypeScript with strict mode
- Define types in `src/lib/types.ts` for shared domain models
- Use type imports: `import type { Agent } from '@/lib/types'`
- Leverage Zod for runtime validation in AI flows

### Server Actions
- Place in `src/actions/` directory
- Always include `'use server'` directive at top of file
- Return success/error objects: `{ success: boolean, data?: T, error?: string }`
- Handle errors gracefully with try/catch

### Component Development
- Use ShadCN UI components from `src/components/ui/` as building blocks
- Follow existing patterns in dashboard-layout.tsx for page structure
- Use PageHeader component for consistent page titles
- Apply dark theme colors consistently

### Data & State
- Currently uses mock data from `src/lib/mock-data.ts`
- No database persistence yet - all data is in-memory
- When adding DB, consider maintaining mock data for development

## Security Considerations

This project implements **OWASP AI security principles**:
- Monitor agent behavior for anomalies
- Enforce policies with Rego (OPA integration planned)
- Track configuration drift (Shadow Monitor)
- Analyze violations against MAESTRO, AIVSS, SEI SSVC frameworks
- Risk scoring and trending for proactive security

When adding features, consider:
- Input validation for all user-provided data
- Secure handling of agent logs (may contain sensitive data)
- Proper error messages (don't leak sensitive details)
- Rate limiting for AI flows (Genkit handles most of this)
