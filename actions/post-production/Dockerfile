FROM cgr.dev/chainguard/wolfi-base@sha256:1fd3cdb8fe2043bea347fdd4be67e8191a5c4004a1325266c61ecf1ca2dc91fa

RUN apk add --no-cache bash curl jq sed git tzdata

COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh
ENTRYPOINT ["/entrypoint.sh"]
