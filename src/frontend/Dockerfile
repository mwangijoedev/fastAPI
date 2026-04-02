# frontend/Dockerfile

FROM node:20-alpine

WORKDIR /app

# Copy package files first (same layer caching benefit)
COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173

# Vite needs --host to be reachable outside the container
CMD ["npm", "run", "dev", "--", "--host"]