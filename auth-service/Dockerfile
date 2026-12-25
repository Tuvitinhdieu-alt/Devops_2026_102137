FROM node:22-bookworm-slim
WORKDIR /app
RUN chown node:node /app
COPY --chown=node:node package*.json ./
USER node
RUN npm ci --omit=dev
COPY --chown=node:node . .
EXPOSE 5000
CMD ["npm", "start"]
