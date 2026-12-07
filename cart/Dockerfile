FROM node:24.23.0
EXPOSE 8080
#create /app directory and move inside /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
RUN npm install
CMD ["node", "server.js"]