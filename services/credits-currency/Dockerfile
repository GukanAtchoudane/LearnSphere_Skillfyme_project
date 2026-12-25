FROM node:22-alpine3.24
RUN apk update && apk upgrade --no-cache
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY src ./src
ENV NODE_ENV=production
EXPOSE 9105
CMD ["node", "src/server.js"]
