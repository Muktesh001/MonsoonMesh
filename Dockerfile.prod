# Production Docker image for MonsoonMesh
# Optimized for Railway.app, Render, Heroku, or any cloud platform

FROM node:20-alpine AS builder

WORKDIR /workspace

# Copy package files
COPY package.json package-lock.json ./
COPY apps/api/package.json ./apps/api/
COPY apps/web/package.json ./apps/web/
COPY apps/worker/package.json ./apps/worker/

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build all packages
RUN npm run build

# Production stage - minimal image
FROM node:20-alpine

WORKDIR /app

# Install only production dependencies
COPY package.json package-lock.json ./
COPY apps/api/package.json ./apps/api/
COPY apps/web/package.json ./apps/web/
COPY apps/worker/package.json ./apps/worker/

RUN npm ci --omit=dev

# Copy built artifacts from builder
COPY --from=builder /workspace/apps/api/dist ./apps/api/dist
COPY --from=builder /workspace/apps/web/dist ./apps/web/dist
COPY --from=builder /workspace/database ./database

# Create uploads directory
RUN mkdir -p /app/uploads

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD node -e "fetch('http://localhost:' + (process.env.PORT || 3000)).then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

# Run migrations and start API server
CMD ["sh", "-c", "node apps/api/dist/scripts/migrate.js && node apps/api/dist/src/index.js"]
