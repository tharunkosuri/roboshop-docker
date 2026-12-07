FROM node:24.23.0
EXPOSE 8080
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
ENV CATALOGUE_HOST= "catalogue" \
    REDIS_HOST= "redis" \
    CATALOGUE_PORT= "8080"
CMD ["node", "server.js"]