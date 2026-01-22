FROM node:22-alpine AS builder

WORKDIR /opt/server

COPY package*.json ./

RUN npm ci --only=production

COPY server.js ./server.js

FROM node:14-alpine 

ENV NODE_ENV=production
ENV INSTANA_AUTO_PROFILE=true
                                                     
COPY --from=builder /opt/server  /opt/server

# Expose application port
EXPOSE 8080

USER node

CMD ["node", "opt/server/server.js"]