# =============================================================================
# Wizer Signage API — multi-stage Dockerfile (pnpm monorepo)
#
# IMPORTANT: the build context is the REPOSITORY ROOT, not apps/api, so that
# this Dockerfile can access pnpm-workspace.yaml, the lockfile and the internal
# workspace packages (packages/*) that the API consumes as TS source.
#
# In docker-compose this is wired up as:
#   services:
#     api:
#       build:
#         context: .                 # repo root
#         dockerfile: apps/api/Dockerfile
# =============================================================================

# --- Base --------------------------------------------------------------------
# Pin a concrete Node 26 alpine image and install pnpm@9 (see below).
FROM node:26-alpine AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
# Corepack is NOT shipped in node:26-alpine — Node removed it from the
# distribution after 24, so `corepack enable` exits 127. pnpm is installed
# directly instead, pinned to the exact version in the root package.json
# `packageManager` field so the image resolves the lockfile identically to
# local development. Keep this in step with that field.
RUN npm install -g pnpm@9.12.0
WORKDIR /app

# --- Dependencies ------------------------------------------------------------
# Copy only the manifests first to maximise Docker layer caching: dependency
# layers are only rebuilt when a package.json or the lockfile changes.
FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml turbo.json ./
# Shared TS base config — extended by the API build (tsconfig.build.json) and by
# the internal packages' build configs below.
COPY tsconfig.base.json ./
COPY apps/api/package.json ./apps/api/package.json
COPY packages/types/package.json ./packages/types/package.json
COPY packages/shared/package.json ./packages/shared/package.json
COPY packages/ui/package.json ./packages/ui/package.json
# Install the API and its workspace dependency graph only.
RUN pnpm install --filter @wizer/api... --frozen-lockfile

# --- Build -------------------------------------------------------------------
FROM base AS build
ENV PATH="$PNPM_HOME:$PATH"
# Reuse the resolved node_modules from the deps stage.
COPY --from=deps /app /app
# Bring in the full source for the API and the workspace packages it imports.
COPY apps/api ./apps/api
COPY packages ./packages
# Generate the Prisma client (required before the TS build can typecheck the
# generated model types).
RUN pnpm --filter @wizer/api db:generate
# Compile the NestJS app AND the internal workspace packages it consumes
# (@wizer/shared, /types). The trailing `...` includes the API's
# workspace dependencies and pnpm runs them in topological order (types/shared
# before api). This emits each package's dist/ JS so the runtime image carries
# compiled JavaScript, not raw TypeScript source.
RUN pnpm --filter "@wizer/api..." build
# Prune dev dependencies for a lean runtime node_modules.
# NOTE: `pnpm deploy` targets exactly ONE project — it already bundles the
# target's workspace dependencies (@wizer/shared, /types) into the
# deployed node_modules. A trailing `...` would expand the filter to those
# workspace projects too and pnpm refuses (ERR_PNPM_CANNOT_DEPLOY_MANY).
RUN pnpm --filter @wizer/api --prod deploy /app/deploy
# Re-generate the Prisma client INTO the pruned deploy tree so the runtime image
# carries it (avoids the pnpm-deploy + hoisted-.prisma gotcha). prisma is a
# production dependency, so its CLI is present under deploy/node_modules/.bin.
RUN cd /app/deploy && ./node_modules/.bin/prisma generate --schema /app/apps/api/prisma/schema.prisma

# --- Runtime -----------------------------------------------------------------
FROM node:26-alpine AS runtime
ENV NODE_ENV=production
ENV API_PORT=3001
WORKDIR /app

# Prisma's schema/query engines (linux-musl-openssl-3.0.x) need OpenSSL/libssl
# at runtime to start and connect; node:26-alpine does not ship it. Install it
# as root before dropping to the unprivileged user, otherwise `prisma migrate
# deploy` / the client fail with "failed to detect the libssl/openssl version".
# busybox (and its ssl_client) comes with the base image and nothing else here
# refreshes it, so pull the fixed version forward (CVE-2026-124747).
RUN apk --no-cache upgrade busybox busybox-binsh ssl_client \
 && apk add --no-cache openssl

# The runtime launches compiled JavaScript directly and uses Prisma's bundled
# executable, so npm/npx are unnecessary in production. Remove the package
# manager shipped by the Node base image to keep its dependency tree (and any
# package-manager-only CVEs) out of the deployable API image.
RUN rm -rf /usr/local/lib/node_modules/npm \
    && rm -f /usr/local/bin/npm /usr/local/bin/npx

# Run as the unprivileged "node" user shipped in the base image.
COPY --from=build --chown=node:node /app/deploy/node_modules ./node_modules
COPY --from=build --chown=node:node /app/apps/api/dist ./dist
COPY --from=build --chown=node:node /app/apps/api/package.json ./package.json
# Schema + migrations so `prisma migrate deploy` can run from this image
# (prisma CLI ships in node_modules as a production dependency).
COPY --from=build --chown=node:node /app/apps/api/prisma ./prisma

# Create the upload spool and hand it to `node` BEFORE dropping privileges.
#
# UPLOAD_TMP_DIR (infra/docker/docker-compose.yml:64) is a named volume mounted
# at this path. Docker materialises a volume mountpoint that does not exist in
# the image as root:root 0755 — so uid 1000 could not write into it, and EVERY
# file upload failed while URL content kept working.
#
# The failure landed one step later than you would expect, which is why it was
# not obvious: mkdirSync(dir,{recursive:true}) in common/upload/disk-upload.ts:46
# SUCCEEDS on an already-existing directory without needing write permission, so
# multer's destination callback returned cleanly and the EACCES surfaced from the
# write stream instead. That is not a MulterError, so Nest passed it through
# untouched and the user saw a generic 500.
#
# Creating it here means the mountpoint exists in the image with the right owner,
# and Docker preserves that ownership when it materialises the volume over it.
RUN mkdir -p /var/tmp/wizer-uploads && chown node:node /var/tmp/wizer-uploads

USER node
EXPOSE 3001

# READINESS check. /api/health answers from process.uptime() and never touches
# the database, so a container that has lost its DB connection reported healthy
# forever and the restart policy never fired. /api/health/ready runs SELECT 1
# and returns 503 when the database is unreachable.
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.API_PORT||3001)+'/api/health/ready').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["node", "dist/main.js"]
