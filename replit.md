# Overview

FeirApp is a Progressive Web Application designed specifically for street vendors (feriantes) to manage their business operations. The application focuses on order management, product catalog creation, and receipt printing functionality with offline capabilities. Built with React, TypeScript, and a Node.js/Express backend, it provides a mobile-first interface optimized for touch interactions and real-world vendor environments.

# User Preferences

Preferred communication style: Simple, everyday language.
Authentication system: Implemented Replit Auth with login/logout functionality.
Configuration requirements: Added Bluetooth printer connection support and settings page.
Database: Migrated from memory storage to PostgreSQL with user-specific data isolation.

# System Architecture

## Frontend Architecture
The client-side is built using React with TypeScript, featuring a component-based architecture with shadcn/ui components for consistent design. The application uses TanStack Query for server state management and implements a Progressive Web App structure with service workers for offline functionality. The interface is designed mobile-first with bottom navigation and touch-optimized interactions.

## Backend Architecture
The server uses Express.js with TypeScript, implementing a RESTful API structure. The application can operate with either in-memory storage (MemStorage) or database storage using Drizzle ORM with PostgreSQL. The backend provides endpoints for product management, order processing, and daily sales summaries.

## Data Storage Solutions
The application supports dual storage approaches:
- **Local Storage**: Browser localStorage for offline functionality and data persistence
- **Database**: PostgreSQL with Drizzle ORM for server-side data persistence
- **Memory Storage**: In-memory storage for development and testing

## Schema Design
The data model includes three main entities:
- **Products**: Catalog items with complements/add-ons, pricing, and metadata
- **Orders**: Customer orders with status tracking, product selections, and pricing calculations
- **Daily Summaries**: Aggregated sales data for reporting and analytics

## PWA Implementation
The application includes full Progressive Web App capabilities with:
- Service worker for offline functionality and caching
- Web app manifest for installation on mobile devices
- Responsive design optimized for mobile and tablet usage
- Touch-friendly interface with large buttons and clear navigation

## Print Integration
The system includes receipt printing functionality designed for thermal printers commonly used by vendors. Print receipts are formatted for 58mm thermal paper with order details, pricing, and timestamps.

# External Dependencies

## Core Framework Dependencies
- **React 18**: Frontend framework with hooks and modern patterns
- **TypeScript**: Type safety across frontend and backend
- **Express.js**: Backend web framework for API development
- **Vite**: Build tool and development server with HMR

## UI and Styling
- **shadcn/ui**: Component library built on Radix UI primitives
- **Tailwind CSS**: Utility-first CSS framework for styling
- **Radix UI**: Headless UI components for accessibility
- **Lucide Icons**: Icon library for consistent iconography

## State Management and Data Fetching
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form state management and validation
- **Zod**: Runtime type validation and schema definition

## Database and Storage
- **Drizzle ORM**: TypeScript-first ORM for database operations
- **PostgreSQL**: Primary database (via @neondatabase/serverless)
- **Browser localStorage**: Client-side data persistence

## Development and Build Tools
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Autoprefixer
- **tsx**: TypeScript execution for development server

## PWA and Mobile Optimization
- **Service Workers**: Offline functionality and caching
- **Web App Manifest**: Native app-like installation
- **Responsive Design**: Mobile-first approach with touch optimization