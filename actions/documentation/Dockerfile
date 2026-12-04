FROM cgr.dev/chainguard/go:latest-dev@sha256:9b7f81f9d877d6d89ba3389359b8763f0b2adbe0744b651804a9a27bb4ab4099 AS build

WORKDIR /app

COPY go.mod ./
COPY go.sum ./
RUN go mod download

COPY *.go ./

RUN go build -o /naisparser


FROM cgr.dev/chainguard/wolfi-base@sha256:2e22ccbdda930c47e6b315a6a41a7480c595fc0a0ddfadda0fad58b1edb86e54

RUN apk add --no-cache bash curl jq sed git tzdata

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

COPY --from=build /naisparser /go/naisparser

ENTRYPOINT ["/entrypoint.sh"]
