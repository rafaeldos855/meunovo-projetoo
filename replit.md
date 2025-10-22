# A7Brilhooo Estética Automotiva - Agendamento Online

## Overview

A7Brilhooo is a premium automotive detailing service booking platform designed for Brazilian customers. The application provides an elegant, mobile-first interface for customers to schedule automotive aesthetic services, paired with a secure administrative dashboard for managing appointments. The system emphasizes a luxury automotive brand aesthetic while maintaining ease of use and accessibility.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System:**
- React 18+ with TypeScript for type-safe component development
- Vite as the build tool and development server for fast HMR and optimized production builds
- Wouter for lightweight client-side routing (no React Router dependency)

**UI Component System:**
- Shadcn/ui component library using Radix UI primitives for accessibility
- Tailwind CSS for utility-first styling with custom design tokens
- CSS Variables for theming support (dark mode primary, light mode secondary)
- Custom font stack: Oswald (headlines), Inter (body), Rajdhani (accent/numbers)

**State Management:**
- TanStack Query (React Query) for server state management and data fetching
- React Hook Form with Zod validation for form state and validation
- Local component state with React hooks for UI interactions

**Design System:**
- Hybrid approach: Automotive luxury aesthetic + Material Design patterns
- Dark mode-first design (deep charcoal backgrounds, gold accents)
- Premium color palette inspired by Mercedes-Benz and Tesla digital experiences
- Mobile-first responsive design with breakpoint-based layouts

### Backend Architecture

**Server Framework:**
- Express.js REST API with TypeScript
- Session-based authentication using express-session
- Middleware pattern for request logging and error handling

**API Design:**
- RESTful endpoints organized by resource type
- JSON request/response format
- Centralized error handling middleware
- Request/response logging with performance metrics

**Authentication & Authorization:**
- Session-based authentication with HTTP-only cookies
- Bcrypt for password hashing with salt rounds
- Session secret from environment variables
- Role-based access (admin-only routes protected by middleware)
- Automatic admin creation on first login for setup

**Data Validation:**
- Zod schemas for runtime type validation
- Shared validation schemas between client and server via `@shared` directory
- Drizzle-zod integration for database schema validation

### Database Architecture

**ORM & Database:**
- Drizzle ORM for type-safe database queries
- PostgreSQL via Neon serverless adapter with WebSocket support
- Schema-first approach with TypeScript type inference

**Schema Design:**
- `admins` table: Admin user credentials (username, hashed password)
- `bookings` table: Customer appointments with unique constraint on date+time
- Timestamps for audit trails (createdAt)
- Auto-incrementing integer primary keys

**Data Access Pattern:**
- Repository pattern via `DatabaseStorage` class implementing `IStorage` interface
- Abstraction layer for potential storage backend changes
- CRUD operations for bookings and admin management
- Backward compatibility layer for legacy "users" terminology

### External Dependencies

**Database Service:**
- Neon Serverless PostgreSQL (via @neondatabase/serverless)
- WebSocket connection for real-time capabilities
- Connection pooling via pg-pool
- DATABASE_URL environment variable for connection string

**UI Component Libraries:**
- Radix UI primitives (@radix-ui/*) for accessible, unstyled components
- Lucide React for consistent iconography
- date-fns with pt-BR locale for Brazilian date formatting
- cmdk for command palette functionality

**Development Tools:**
- Replit-specific plugins for error overlay and cartographer integration
- ESBuild for server bundle compilation
- Drizzle Kit for database migrations and schema management

**Session Storage:**
- connect-pg-simple for PostgreSQL-backed session storage
- Alternative to default memory store for production scalability

**Security:**
- bcrypt for password hashing (v6+)
- express-session with secure cookie configuration
- SESSION_SECRET environment variable for signing cookies