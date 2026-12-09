FROM node:20-alpine

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

EXPOSE 5173

# Dev server; docker-compose mounts ./frontend for live reload.
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
