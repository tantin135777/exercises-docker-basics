FROM ubuntu:24.04

EXPOSE 8080

WORKDIR /usr/src/app

RUN apt-get update && apt-get install -y curl

RUN curl -fsSL https://go.dev/dl/go1.16.15.linux-amd64.tar.gz \
    | tar -xz -C /usr/local

ENV PATH="/usr/local/go/bin:${PATH}"

COPY . .

RUN go build && chmod +x ./server

ENV PORT=8080

ENV REQUEST_ORIGIN=https://example.com

CMD ["./server"]

