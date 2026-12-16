# Build stage
FROM node:22.23.4-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the application (use webpack instead of turbopack for production)
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# Runtime stage: next.config.ts uses `output: 'export'` (the same static build the
# Go binary embeds), so there is no .next/standalone or server.js. Serve `out/`
# under the configured basePath with an unprivileged nginx instead.
FROM nginxinc/nginx-unprivileged:1.27-alpine AS runner

COPY --chown=nginx:nginx nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder --chown=nginx:nginx /app/out /usr/share/nginx/html/webui

EXPOSE 3000
