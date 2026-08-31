# Hospital Appointment API

A TypeScript backend project using Prisma and PostgreSQL for managing hospital appointments.

## Features

- Patient CRUD operations
- Doctor CRUD operations
- Appointment booking and management
- Prisma ORM with PostgreSQL
- Database seeding
- TypeScript test script

## Testing

```bash
npx tsc --noEmit
npx prisma db seed
npx ts-node src/test.ts