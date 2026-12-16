FROM node:24-slim

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY server.js ./
COPY views/ ./views/

USER node
EXPOSE 80
CMD ["node", "server.js"]