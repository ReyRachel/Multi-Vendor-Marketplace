# Multi-Vendor-Marketplace

A Next.js marketplace application with storefront, account and protected routes, database migrations and integrations for commerce workflows.

Based on [SouravGRoy/Renivet](https://github.com/SouravGRoy/Renivet). The original documentation is preserved in [README.original.md](README.original.md).

## Technology

Next.js, React, TypeScript, PostgreSQL, Drizzle, Clerk, Redis, UploadThing, Razorpay and Resend.

## Getting started

Prerequisites include Node.js and npm. Some integrations require separate service accounts and credentials.

Install dependencies with npm install. Configure .env.local according to env.ts, provision the external services, then run npm run dev and open http://localhost:3000.

## Project guide

Environment validation in env.ts lists the required database, authentication, Redis, upload, email, payment, analytics and shipping credentials. The src/app directory contains routes and drizzle contains migrations. Database scripts include npm run db:gen, npm run db:push and npm run db:mig. Review changes and back up your database before applying migrations.

## Development and deployment

Review the scripts in package.json for the available development, build and maintenance commands. Configure environment variables on the deployment platform and keep secrets out of version control. Client-exposed environment variables should contain only values intended for browsers or mobile apps.

The repository is a copy of an existing project. Features and external integrations have not been independently validated in this copy. Test authentication, permissions, integrations and database changes in a separate development environment before production use.

## Attribution and license

Source: [SouravGRoy/Renivet](https://github.com/SouravGRoy/Renivet). No license file was identified in the source repository. Check the original project's permissions before reuse or redistribution.
