# syntax=docker/dockerfile:1
FROM golang:1.26.0-alpine AS builder

WORKDIR /app

COPY . .

RUN --mount=type=cache,id=go-mod,target=/go/pkg/mod \
    --mount=type=cache,id=go-build,target=/root/.cache/go-build \
    GOTOOLCHAIN=local CGO_ENABLED=0 GOOS=linux \
    go build -trimpath -ldflags="-s -w" -o main cmd/community/main.go

FROM alpine:3.22

COPY --from=builder /app/main /usr/local/bin/main
USER nobody

EXPOSE 8082

CMD ["/usr/local/bin/main"]