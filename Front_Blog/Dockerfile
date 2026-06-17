# Stage 1: Build the React application
FROM node:20-alpine AS build

# Install pnpm and configure built dependencies
RUN npm install -g pnpm && pnpm config set only-built-dependencies esbuild

WORKDIR /app

# Copy package list and install dependencies
COPY package.json ./
RUN pnpm install --frozen-lockfile || pnpm install

# Copy application source
COPY . .

# Build application
RUN pnpm build

# Stage 2: Serve the application using Nginx
FROM nginx:stable-alpine

# Copy build files to Nginx public folder
COPY --from=build /app/dist /usr/share/nginx/html

# Expose Nginx default port
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
