# 🔗 URL Shortener — Production-Ready Full-Stack Application

A scalable, type-safe URL shortening service built using **Next.js (App Router), TypeScript, Prisma ORM, PostgreSQL, and NextAuth**.

This project is designed with production architecture patterns in mind — focusing on performance, data integrity, and extensibility.

---

## 🧠 Architecture Overview

### High-Level Flow

1. Client submits a URL.
2. Server validates and normalizes the input.
3. A collision-resistant short code is generated.
4. The mapping is stored in PostgreSQL via Prisma.
5. Requests to `/{shortCode}` perform an indexed lookup.
6. Server responds with a 307/308 redirect.

---

## 🏗 System Design

### Application Layer

- **Next.js App Router**
  - Server Components for reduced client bundle size
  - Route handlers for API logic
  - Dynamic route segment `[shortCode]` for redirection
- Server-side execution ensures fast redirects and avoids client-side overhead.

### Data Layer

- **PostgreSQL**
- Indexed `shortCode` column for O(1) lookups
- Unique constraints to prevent collisions
- Prisma ORM for:
  - Type-safe queries
  - Schema migrations
  - Environment portability

Example schema:

```prisma
model Url {
  id        String   @id @default(cuid())
  original  String
  shortCode String   @unique
  userId    String?
  createdAt DateTime @default(now())

  @@index([shortCode])
}
```

---

## 🔐 Authentication Architecture

- Integrated with **NextAuth**
- Prisma Adapter for persistent sessions
- Optional user-link association
- Protected routes via middleware or server guards

Authentication is modular and supports:
- Anonymous link creation
- Authenticated dashboard (future extension)
- Role-based feature expansion

---

## ⚡ Performance Considerations

### 1️⃣ Indexed Redirect Lookups
Short code lookups are indexed in PostgreSQL to ensure constant-time resolution.

### 2️⃣ Server-Side Redirect
Redirection occurs in the route handler to:
- Avoid unnecessary hydration
- Reduce client bundle execution
- Improve TTFB

### 3️⃣ Minimal Client JavaScript
Use of Server Components reduces shipped JS and improves performance.

### 4️⃣ Database Efficiency
- Short code uniqueness enforced at DB level
- Retry strategy on collision
- Prepared queries via Prisma

---

## 🧮 Short Code Generation Strategy

- Randomized alphanumeric generation
- High entropy space (e.g., base62)
- Database-level uniqueness constraint
- Collision retry logic

This avoids:
- Predictable incremental IDs
- Enumeration vulnerabilities
- Easy brute-force discovery

---

## 🧱 Project Structure

```
.
├── app/
│   ├── api/              # Route handlers
│   ├── [shortCode]/      # Dynamic redirect route
│   └── page.tsx          # Landing page
├── components/           # Reusable UI modules
├── lib/                  # DB client, utilities
├── prisma/               # Schema & migrations
├── middleware.ts         # Auth / route guards
└── types/                # Shared TypeScript types
```

---

## 🔍 Error Handling Strategy

- URL validation before DB write
- Graceful fallback for:
  - Invalid short codes (404)
  - Malformed URLs
- Centralized DB client instance to avoid connection leaks

---

## 🛠 Development Setup

### Clone the repository

```bash
git clone https://github.com/your-username/url-shortener.git
cd url-shortener
npm install
```

### Environment Variables

Create a `.env` file:

```
DATABASE_URL=
NEXTAUTH_SECRET=
NEXTAUTH_URL=
```

### Run Migrations

```bash
npx prisma migrate dev
```

### Start Development Server

```bash
npm run dev
```

---

## ☁️ Deployment Considerations

Optimized for:
- Vercel
- Serverless environments
- Edge-compatible routing (optional enhancement)

Key concerns handled:
- Connection pooling
- Environment variable isolation
- Prisma client reuse pattern

---

## 🔒 Security Considerations

- Input sanitization
- URL validation
- Unique constraint enforcement
- Optional authentication enforcement
- Avoids sequential ID exposure
- Prevents open redirect misuse by validating protocol

---

## 📈 Potential Extensions

- Click tracking with event logging table
- Expiration policies (TTL)
- Custom aliases
- QR code generation
- Rate limiting (Redis)
- Analytics dashboard
- Link preview metadata fetching
- Caching layer

---

## 🧪 Testing Strategy (Suggested)

- Unit tests for short code generator
- Integration tests for redirect route
- DB constraint validation tests
- Authentication flow testing

---

## 🎯 Why This Project Matters

This is not just a CRUD demo — it demonstrates:

- Full-stack system design
- Secure identifier generation
- Database modeling
- Production deployment awareness
- Authentication integration
- Performance-oriented backend routing
- Type-safe architecture
