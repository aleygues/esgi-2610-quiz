# Optimized version with build stages
FROM node:26-alpine3.24 AS deps

WORKDIR /app
RUN npm install -g yarn
COPY package.json yarn.lock ./
RUN yarn

FROM node:26-alpine3.24 AS builder

WORKDIR /app
RUN npm install -g yarn
COPY --from=deps /app/node_modules ./node_modules
COPY package.json ./
COPY tsconfig.json ./
COPY src ./src
RUN yarn build

# target this stage for development with live reloading
FROM node:26-alpine3.24 AS dev 

WORKDIR /app
RUN npm install -g yarn
COPY --from=deps /app/node_modules ./node_modules
COPY package.json ./
COPY tsconfig.json ./
COPY src ./src

CMD ["yarn", "dev"]

# target this stage for production with optimized build
FROM node:26-alpine3.24 AS main

WORKDIR /app
RUN npm install -g yarn
COPY --from=builder /app/dist ./dist
COPY package.json ./
RUN yarn install --production

CMD ["yarn", "start"]

# Unoptimized old version
# FROM node:26-alpine3.24
# 
# WORKDIR /app
# 
# COPY package.json yarn.lock ./
# RUN npm install -g yarn
# RUN yarn
# 
# COPY tsconfig.json ./
# COPY src ./src
# 
# EXPOSE 3000
# 
# CMD ["yarn", "dev"]