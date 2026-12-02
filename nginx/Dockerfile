# Stage 1: Build frontend
FROM node:20-alpine AS frontend-builder

WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci --legacy-peer-deps
COPY frontend/ .
RUN npm run build

# Stage 2: Nginx with frontend
FROM nginx/nginx-unprivileged:1.30.7-alpine3.24

USER root
RUN apk upgrade --no-cache
# hadolint ignore=DL3018
RUN apk add --no-cache \
      gettext \
      brotli-libs \
      curl \
      libcurl \
    && rm -f /etc/nginx/conf.d/default.conf

COPY --from=frontend-builder /app/dist /usr/share/nginx/html
COPY nginx/nginx-prod.conf /etc/nginx/conf.d/
COPY nginx/security-headers.conf /etc/nginx/snippets/security-headers.conf
COPY nginx/docker-entrypoint.sh /docker-entrypoint.d/40-runtime-env.sh

RUN chmod +x /docker-entrypoint.d/40-runtime-env.sh \
    && chown -R nginx:nginx /usr/share/nginx/html /docker-entrypoint.d/40-runtime-env.sh

USER nginx

EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]