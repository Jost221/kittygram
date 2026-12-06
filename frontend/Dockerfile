FROM node:22-bookworm-slim
WORKDIR /app
ARG PUBLIC_URL=/kittygram
ARG REACT_APP_API_URL=/kittygram
ENV PUBLIC_URL=$PUBLIC_URL REACT_APP_API_URL=$REACT_APP_API_URL

COPY package.json package.json
COPY package-lock.json package-lock.json

RUN npm ci --no-audit --no-fund

COPY . .
RUN npm run build
RUN npm install --global http-server

CMD ["npx", "-y", "http-server", "-p", "8000", "/app/build"]
