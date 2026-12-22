FROM ubuntu:24.04

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y curl

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash - \
    && apt-get install -y nodejs

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build && npm install -g serve

EXPOSE 5001

ENTRYPOINT ["serve", "-s", "build", "-l", "5001"]
