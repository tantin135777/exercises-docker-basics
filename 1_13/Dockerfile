FROM golang:1.16.15

EXPOSE 8080

WORKDIR /usr/src/app

COPY . .

RUN go build && chmod +x ./server

ENV PORT=8080

ENV REQUEST_ORIGIN=https://example.com

CMD ["./server"]

