# syntax=docker/dockerfile:1
FROM golang:1.26.0-alpine AS builder

WORKDIR /src

COPY go.mod go.sum ./
COPY cmd ./cmd

RUN --mount=type=cache,id=go-mod,target=/go/pkg/mod \
    --mount=type=cache,id=go-build,target=/root/.cache/go-build \
    GOTOOLCHAIN=local CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /upload ./cmd/upload

FROM alpine:3.22

RUN mkdir /uploads && chown nobody:nobody /uploads

COPY --from=builder /upload /usr/local/bin/upload

ENV UPLOAD_ROOT=/uploads

USER nobody

EXPOSE 8088

ENTRYPOINT ["/usr/local/bin/upload"]