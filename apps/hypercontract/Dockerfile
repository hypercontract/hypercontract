FROM node:26@sha256:6d0ae40489ede3f88e546051a5cfb39e4f84390909f8966590da1956b37ad65c AS builder
WORKDIR /usr/src/app
# docker build is expected to be run with the root of the repository as the build context
COPY . ./
RUN npm ci
RUN npm run build:hypercontract

FROM node:26@sha256:6d0ae40489ede3f88e546051a5cfb39e4f84390909f8966590da1956b37ad65c
WORKDIR /usr/src/app
COPY --from=builder /usr/src/app/package.json /usr/src/app/package-lock.json ./
COPY --from=builder /usr/src/app/apps/hypercontract/package.json ./apps/hypercontract/
COPY --from=builder /usr/src/app/apps/hypershop/package.json ./apps/hypershop/
COPY --from=builder /usr/src/app/libs/express/package.json ./libs/express/
COPY --from=builder /usr/src/app/libs/profile/package.json ./libs/profile/
RUN npm ci --omit=dev
COPY --from=builder /usr/src/app/apps/hypercontract/dist/ ./apps/hypercontract/dist/
COPY --from=builder /usr/src/app/libs/express/dist/ ./libs/express/dist/
COPY --from=builder /usr/src/app/libs/profile/dist/ ./libs/profile/dist/
EXPOSE 80
ENV PORT=80
ENV NODE_ENV=production
CMD ["node", "apps/hypercontract/dist/main.js"]
