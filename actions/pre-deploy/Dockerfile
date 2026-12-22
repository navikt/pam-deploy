FROM cgr.dev/chainguard/wolfi-base@sha256:2784fca8e78c1f0625487a63bc01b0c86c5fe66c1f3f67ed6bbed48aa6f16200

RUN apk add --no-cache bash curl jq sed git tzdata

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
