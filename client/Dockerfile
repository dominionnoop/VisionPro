FROM node:20-alpine AS base

WORKDIR /app
COPY package*.json ./
RUN npm install

# In dev mode, we map volumes for hot-reloading
ENV PORT=3000
EXPOSE 3000

CMD ["npm", "run", "dev"]
