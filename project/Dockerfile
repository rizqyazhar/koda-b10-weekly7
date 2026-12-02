FROM node:24.12.0-slim AS builder

WORKDIR /var/app

COPY package.json package-lock.json .

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:stable-alpine3.24-perl

WORKDIR /var/app

COPY --from=builder /var/app/dist .
COPY --from=builder /var/app/nginx/project.conf /etc/nginx/conf.d/default.conf

CMD [ "nginx", "-g", "daemon off;" ]