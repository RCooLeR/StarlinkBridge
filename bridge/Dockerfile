# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.27.5-alpine3.24@sha256:73ccbb50bd7aee45389a12248d61e76f144a841429551fd6208201b535b09868 AS builder
ARG TARGETOS
ARG TARGETARCH
ARG VERSION=dev
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download
COPY . .
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" -o /out/starlink-bridge .

FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache ca-certificates \
    && addgroup -S -g 10001 bridge \
    && adduser -S -D -H -u 10001 -G bridge bridge \
    && mkdir -p /app/config /app/data \
    && chown -R bridge:bridge /app
COPY --from=builder --chmod=0755 /out/starlink-bridge /usr/bin/starlink-bridge
USER 10001:10001
WORKDIR /app
EXPOSE 9091
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 CMD ["/usr/bin/starlink-bridge", "healthcheck"]
ENTRYPOINT ["/usr/bin/starlink-bridge"]
CMD ["serve"]
