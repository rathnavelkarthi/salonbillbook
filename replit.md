# SalonPro Business Management System

## Overview

SalonPro is a comprehensive business management application designed for salons, spas, and service-based businesses. The system provides a complete solution for managing appointments, clients, staff, inventory, point-of-sale transactions, and business reporting. Built as a full-stack web application, it offers an intuitive interface for daily operations while maintaining robust data management capabilities.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Full-Stack Architecture
The application follows a monorepo structure with clear separation between client and server code:

- **Frontend**: React-based SPA using Vite as the build tool and bundler
- **Backend**: Express.js server with TypeScript for type safety
- **Database**: PostgreSQL with Drizzle ORM for schema management and migrations
- **Authentication**: Replit Auth integration with OpenID Connect
- **UI Framework**: Radix UI components with shadcn/ui design system and Tailwind CSS

### Frontend Architecture
The client application is structured as a modern React SPA:

- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **Form Handling**: React Hook Form with Zod validation
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Layout**: Main layout with sidebar navigation and responsive design

### Backend Architecture
The server follows Express.js patterns with modular organization:

- **API Routes**: RESTful endpoints organized by resource type
- **Database Layer**: Drizzle ORM with connection pooling via Neon serverless
- **Session Management**: Express sessions stored in PostgreSQL
- **Authentication Middleware**: Passport.js with OpenID Connect strategy
- **Error Handling**: Centralized error handling with proper HTTP status codes

### Database Schema Design
The application uses a relational PostgreSQL schema with the following core entities:

- **Users**: System users with role-based access (admin, manager, staff)
- **Clients**: Customer database with contact information and loyalty tracking
- **Staff**: Employee management with specialties and compensation tracking
- **Services**: Service catalog with pricing and duration
- **Appointments**: Scheduling system linking clients, staff, and services
- **Products**: Inventory management with stock levels and supplier information
- **Sales/Transactions**: Point-of-sale system with itemized receipts
- **Sessions**: Secure session storage for authentication

### Key Features Implementation

**Appointment Management**:
- Calendar-based scheduling interface
- Real-time availability checking
- Status tracking (scheduled, confirmed, in-progress, completed, cancelled)
- Integration with staff schedules and service duration

**Client Management**:
- Comprehensive customer profiles
- Search and filtering capabilities
- Loyalty points and spending history tracking
- Contact information management

**Inventory System**:
- Product catalog with categories and pricing
- Stock level monitoring with low-stock alerts
- Supplier management
- Integration with point-of-sale for automatic stock adjustments

**Point of Sale**:
- Cart-based transaction processing
- Service and product sales
- Multiple payment methods
- Receipt generation and sales tracking

**Reporting & Analytics**:
- Revenue tracking and analytics
- Staff performance metrics
- Inventory reports
- Customer analytics

## External Dependencies

### Database & Infrastructure
- **Neon Database**: Serverless PostgreSQL hosting with connection pooling
- **Drizzle ORM**: Type-safe database operations and migration management

### Authentication & Security
- **Replit Auth**: OpenID Connect authentication provider
- **Passport.js**: Authentication middleware with session management
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### Frontend Libraries
- **React 18**: Core UI framework with hooks and context
- **Vite**: Fast build tool and development server
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form state management with validation
- **Wouter**: Lightweight client-side routing
- **Zod**: TypeScript-first schema validation

### UI & Design System
- **Radix UI**: Accessible, unstyled UI components
- **shadcn/ui**: Pre-built component library based on Radix UI
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library

### Payment Processing (Ready for Integration)
- **Stripe**: Payment processing infrastructure (components included)
- **@stripe/stripe-js**: Client-side Stripe integration
- **@stripe/react-stripe-js**: React components for Stripe

### Communication Services
- **SendGrid**: Email service for notifications and receipts (configured but not implemented)

### Development & Build Tools
- **TypeScript**: Static type checking across the stack
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind CSS