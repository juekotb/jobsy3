# replit.md

## Overview

Jobsy is a modern SaaS platform that helps job seekers automatically generate AI-powered CVs and apply to jobs via bulk email sending. The application features a sleek, dark-themed frontend built with React and a Node.js/Express backend, designed to streamline the job application process through intelligent automation.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript for type safety and better development experience
- **Styling**: TailwindCSS with shadcn/ui component library for consistent, modern UI components
- **Animations**: Framer Motion for smooth transitions and interactive elements
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state management and caching
- **Build Tool**: Vite for fast development and optimized production builds

The frontend follows a component-based architecture with reusable UI components and a dark theme design. The application includes sections for hero content, features showcase, pricing tiers, testimonials with professional user photos, and an interactive chatbot widget with glassmorphism effects connected to external webhook AI services.

### Backend Architecture
- **Runtime**: Node.js with Express.js framework for REST API endpoints
- **Language**: TypeScript for type safety across the entire stack
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Session Management**: Express sessions with PostgreSQL session store
- **Development**: Hot reload setup with Vite integration for seamless development

The backend uses a modular structure with separate concerns for routing, storage abstraction, and server setup. Currently implements in-memory storage with interfaces designed for easy migration to persistent database storage.

### Data Storage Solutions
- **Database**: PostgreSQL configured through Drizzle ORM
- **ORM**: Drizzle for type-safe database queries and schema management
- **Migrations**: Database migrations managed through drizzle-kit
- **Session Storage**: PostgreSQL-backed session storage using connect-pg-simple

The database schema includes user management with username/password authentication. The storage layer uses an interface pattern allowing for easy switching between different storage implementations.

### Authentication and Authorization
- **Strategy**: Session-based authentication using Express sessions
- **Storage**: Sessions stored in PostgreSQL for persistence across server restarts
- **Schema**: User table with unique usernames and password storage
- **Validation**: Zod schemas for input validation and type safety

### External Dependencies
- **Database Provider**: Neon Database (serverless PostgreSQL)
- **UI Components**: Radix UI primitives for accessible, unstyled components
- **Icons**: Lucide React for consistent iconography
- **Fonts**: Google Fonts integration (Inter, DM Sans, Architects Daughter)
- **Development**: Replit-specific tooling for deployment and development environment

### AI Integration
- **Chatbot Service**: Connected to external webhook endpoints for AI responses
- **Webhook URLs**: 
  - Primary: https://yousefmesilhy.app.n8n.cloud/webhook-test/abaad939-d962-4cb4-b771-b565c27965f4
  - Fallback: https://yousefmesilhy.app.n8n.cloud/webhook/abaad939-d962-4cb4-b771-b565c27965f4
- **Session Management**: Each chat session has unique session_id and chat_id for conversation memory in n8n
- **Features**: Real-time AI chat responses, loading states, error handling with fallback system, auto-scroll within chatbox