FROM node:24.24.0-alpine

# Set working directory
WORKDIR /app

RUN apk add --no-cache ffmpeg

COPY package.json package-lock.json /app/
RUN npm install

# Copy source code
COPY . /app

ENTRYPOINT ["npm", "start"]
