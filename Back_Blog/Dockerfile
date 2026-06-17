FROM node:20-alpine

# Install pnpm and configure built dependencies
RUN npm install -g pnpm && pnpm config set only-built-dependencies esbuild

WORKDIR /app

# Copy package list and install dependencies
COPY package.json ./
RUN pnpm install --frozen-lockfile || pnpm install

# Copy application source
COPY . .

# Expose backend port
EXPOSE 3000

# Start backend application
CMD ["pnpm", "start"]
