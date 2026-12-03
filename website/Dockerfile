FROM node:20-slim AS build
WORKDIR /app
RUN corepack enable && corepack prepare pnpm@10.28.0 --activate
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM node:20-slim
WORKDIR /app
COPY --from=build /app/build ./build
COPY --from=build /app/server.mjs ./server.mjs
# Numeric, as Eve's strict security profile requires: the image's node user.
USER 1000
EXPOSE 3000
CMD ["node", "server.mjs"]
