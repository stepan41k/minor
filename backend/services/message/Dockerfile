# syntax=docker/dockerfile:1

FROM golang:1.26.0-alpine AS builder

WORKDIR /app

COPY . .

FROM builder AS server-builder

RUN --mount=type=cache,id=go-mod,target=/go/pkg/mod \
    --mount=type=cache,id=go-build,target=/root/.cache/go-build \
    GOTOOLCHAIN=local CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app/main cmd/message/main.go

FROM builder AS migrator-builder

RUN --mount=type=cache,id=go-mod,target=/go/pkg/mod \
    --mount=type=cache,id=go-build,target=/root/.cache/go-build \
    GOTOOLCHAIN=local CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app/migrator cmd/migrator/main.go

FROM alpine:3.22 AS server

COPY --from=server-builder /app/main /usr/local/bin/main
USER nobody

EXPOSE 8083

CMD ["/usr/local/bin/main"]

FROM alpine:3.22 AS migrator

COPY --from=migrator-builder /app/migrator /usr/local/bin/migrator
USER nobody

CMD ["/usr/local/bin/migrator"]
