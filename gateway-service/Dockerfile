# Gateway Service — Express app listening on port 3003
FROM node:22-alpine

# All app files live here inside the container
WORKDIR /usr/src/app

# Copy the dependency manifest first so the npm install layer is cached
# and only re-runs when package.json changes
COPY package*.json ./
RUN npm install --omit=dev && npm cache clean --force

# Copy the application source
COPY . .

# Run as the unprivileged "node" user that ships with the official image
USER node

EXPOSE 3003

CMD ["node", "app.js"]
