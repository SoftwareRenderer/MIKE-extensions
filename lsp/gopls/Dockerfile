# --- Stage 1: Build Stage ---
FROM golang:1-alpine AS builder

ENV GOTOOLCHAIN=local

# ca-certificates for the module proxy's TLS; git stays out — go install fetches via the proxy, and a
# build tool nothing in this stage calls is surface area.
RUN apk add -U ca-certificates

# Install gopls
RUN go install golang.org/x/tools/gopls@latest


# --- Stage 2: Minimal Runtime Stage ---
FROM alpine:latest

# gopls requires the go toolchain for module resolution, diagnostics, etc.
COPY --from=builder /usr/local/go /usr/local/go
ENV PATH=/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

# The task container has no network: a missing module or a go.mod newer than this toolchain must
# fail with go's own refusal, not a dial attempt that hangs until a timeout hides the cause.
ENV GOTOOLCHAIN=local GOPROXY=off

# Copy certificates for HTTPS requests made by gopls/bridge
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

# Copy gopls and sandbox-bridge
COPY --from=builder /go/bin/gopls /usr/local/bin/gopls
COPY sandbox/sandbox-bridge /usr/local/bin/sandbox-bridge

RUN chmod +x /usr/local/bin/sandbox-bridge /usr/local/bin/gopls

# Set working directory
WORKDIR /workspace

# Run sandbox-bridge
CMD ["/usr/local/bin/sandbox-bridge"]
