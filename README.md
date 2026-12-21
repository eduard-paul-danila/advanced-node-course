# Advanced Node.js: blog app (course workspace)

Workspace for the *Node JS: Advanced Concepts* course: a small full-stack blog (Express + MongoDB + React/Redux, Google OAuth) used as the playground for performance and testing topics.

## Stack

- **API:** Express, Mongoose, Passport (Google OAuth 2.0), cookie sessions
- **Client:** React, Redux, React Router (`client/`)
- **Infrastructure used in the course:** Redis (query caching), AWS S3 (image uploads), Puppeteer + Jest (headless browser tests)

## Topics covered

- How the event loop, libuv thread pool and clustering affect Node.js performance
- Caching MongoDB queries in Redis by patching `mongoose.Query.prototype.exec`, with per-user cache keys and invalidation after writes
- Headless browser integration tests with Puppeteer and Jest, including faking authenticated sessions
- Direct-to-S3 uploads with presigned URLs

## Running locally

```bash
npm install && npm install --prefix client
# create config/dev.js with googleClientID, googleClientSecret, mongoURI, cookieKey
npm run dev
```

Secrets are never committed: `config/prod.js` reads them from environment variables and `config/dev.js` is git-ignored.
