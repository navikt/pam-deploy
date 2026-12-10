FROM cgr.dev/chainguard/go:latest-dev@sha256:d73ba9ffbd5dc7174c117143df99adb4a5d1c0e306059a3daff05c8851a3d753 AS build

WORKDIR /app

COPY go.mod ./
COPY go.sum ./
RUN go mod download

COPY *.go ./

RUN go build -o /naisparser


FROM cgr.dev/chainguard/wolfi-base@sha256:1fd3cdb8fe2043bea347fdd4be67e8191a5c4004a1325266c61ecf1ca2dc91fa

RUN apk add --no-cache bash curl jq sed git tzdata

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

COPY --from=build /naisparser /go/naisparser

ENTRYPOINT ["/entrypoint.sh"]
