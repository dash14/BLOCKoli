FROM mcr.microsoft.com/playwright:v1.65.1-noble@sha256:1507cbfc550a63a6b7396791ca4f00df17beb56342d2447b3f106c306f525579

ENV COREPACK_ENABLE_DOWNLOAD_PROMPT=0

# Node.js 25 and later no longer ship Corepack, so install it from its own
# lockfile, which pins the version and its integrity hash. Its bin directory
# provides the pnpm shim.
COPY docker/corepack/package.json docker/corepack/package-lock.json /opt/corepack/
RUN npm ci --prefix /opt/corepack --ignore-scripts --no-audit --no-fund
ENV PATH="/opt/corepack/node_modules/.bin:$PATH"

WORKDIR /app

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN --mount=type=cache,id=pnpm,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile --config.updateNotifier=false
