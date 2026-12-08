FROM node:24.23.0-alpine3.24 AS builder
#create /app directory and move inside /app
WORKDIR /app
COPY package.json ./
COPY *.js ./
#created node_modules
RUN npm install 

FROM node:24.23.0-alpine3.24
WORKDIR /app
EXPOSE 8080
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app
COPY --from=builder /app /app
USER roboshop
CMD ["node", "server.js"]



# FROM node:24.23.0
# EXPOSE 8080
# #create /app directory and move inside /app
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD ["node", "server.js"]