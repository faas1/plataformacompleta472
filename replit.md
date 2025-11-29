# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## Recent Changes (November 29, 2025)

### GitHub Import Setup - COMPLETED (November 29, 2025)
- ✅ Fresh GitHub clone imported to new Replit environment
- ✅ Created .gitignore file with Node.js exclusions
- ✅ Installed all npm dependencies (989 packages)
- ✅ Configured JWT_SECRET secret for secure authentication
- ✅ SESSION_SECRET already configured by Replit
- ✅ PostgreSQL database already provisioned (DATABASE_URL configured)
- ✅ Database migrations executed successfully (npm run db:push)
- ✅ 7 WhatsApp labels seeded automatically in database
- ✅ Verified Vite configuration for Replit proxy (allowedHosts: ['all'], host: 0.0.0.0, port: 5000)
- ✅ Configured workflow "Start application" running npm run dev on port 5000
- ✅ Configured VM deployment (build: npm run build, run: npm start)
- ✅ Application running successfully on port 5000
- ✅ Server initialized with Express backend + Vite dev middleware
- ✅ Background job queues operational
- ✅ All systems ready for use

### Smart Label Layout System (November 29, 2025)
- ✅ **NEW: Smart Layout Generator** - Automatic optimal element positioning based on label dimensions
- ✅ Intelligent element sizing: Calculates optimal font sizes, barcode dimensions, and spacing
- ✅ Adaptive layouts: Compact (small labels), Basic, Standard, and Complete layouts
- ✅ Pre-configured elements: Product name, price, reference, barcode/QR code, logo placeholder, notes
- ✅ Instant preview loading - No delays, smart layout renders immediately when dialog opens
- ✅ Optimized canvas methods: `loadSmartLayout`, `addTextWithContent`, `addImageAtPosition`, `addLogoPlaceholder`
- ✅ Layout info shown in UI (e.g., "Layout Padrão: Com logo e notas")
- ✅ Refresh button to reload smart layout with current settings

### Label Designer - Browser-Only Printing (November 29, 2025)
- ✅ **REMOVED QZ Tray dependency** - No external software download required
- ✅ Integrated full LabelDesigner functionality into LabelConfigDialog popup
- ✅ Dialog now has two tabs: "Impressão Rápida" (Quick Print) and "Designer Visual" (Visual Designer)
- ✅ Both tabs share single canvas instance - real-time preview synchronization
- ✅ Product data auto-loads into canvas immediately when dialog opens
- ✅ Browser-based PDF printing via /api/label-designer/generate-pdf endpoint
- ✅ Works with ANY printer (thermal, inkjet, laser) - no special drivers needed
- ✅ Deleted qzIntegration.ts and all QZ-specific code from usePrinter.ts
- ✅ PrinterConfig.tsx simplified to label configuration only (no printer detection)
- ✅ PrintLabelDialog.tsx deprecated - wrapper redirects to LabelConfigDialog

### Previous UI Improvements
- ✅ Removed "Config. Impressora" from sidebar menu (simplified navigation)
- ✅ Simplified product list action buttons - only Edit and Printer icons
- ✅ Created new LabelConfigDialog component for label configuration
- ✅ Label designer now opens from product list printer icon

## Current Status
- ✅ Application running on port 5000
- ✅ Dependencies installed (989 packages)
- ✅ JWT_SECRET configured for authentication
- ✅ SESSION_SECRET configured by Replit
- ✅ DATABASE_URL connected to Supabase PostgreSQL
- ✅ Database tables created and seeded
- ✅ Background job queues initialized
- ✅ Vite HMR connected
- ✅ Deployment configured for VM
- ⚠️ Supabase client credentials - configure in /configuracoes after login
- ⚠️ Redis not configured (optional - using in-memory cache)
- ⚠️ Default login: admin@example.com (check server logs for password)

## Post-Login Configuration
After logging in, configure integrations via **/configuracoes**:
- Supabase (URL and Anon Key for realtime features)
- Redis (for enhanced caching performance)
- WhatsApp Evolution API
- Google Calendar API
- Pluggy Banking Integration

## User Preferences
- Language preference: Portuguese (Brazilian) for UI messages and console logs

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
- **Frontend Frameworks:** React 18 with TypeScript and Vite.
- **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
- **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
- **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing (works with any printer without external software).

### Technical Implementations
- **Backend Framework:** Express.js with TypeScript.
- **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
- **Authentication:** JWT and session-based, designed for multi-tenant isolation.
- **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
- **Form System:** Multi-page wizard for public forms with page-level validation, progress tracking, and customizable pages.
- **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache. Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
- **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
- **Printing System:** 100% browser-based printing for any printer (thermal, inkjet, laser) via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes, triggering the browser's print dialog. No external software required.

### System Design Choices
- **Deployment Environment:** Node.js 20 on Replit.
- **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
- **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
- **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
- **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.