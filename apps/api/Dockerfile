FROM node:22-bookworm-slim

WORKDIR /app

RUN apt-get update && apt-get install -y openssl && rm -rf /var/lib/apt/lists/*
RUN corepack enable

COPY . .

RUN pnpm install --frozen-lockfile

RUN pnpm --dir apps/api exec prisma generate --schema prisma/schema.prisma

RUN pnpm --dir apps/api build

ENV NODE_ENV=production
ENV PORT=4200

EXPOSE 4200

CMD ["node", "apps/api/dist/src/main.js"]
