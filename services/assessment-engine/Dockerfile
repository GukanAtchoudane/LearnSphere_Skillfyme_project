# Build stage
FROM golang:1.26-alpine3.24 AS builder
RUN apk update && apk upgrade --no-cache
WORKDIR /app
COPY go.mod ./
COPY src ./src
RUN go mod tidy
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o assessment-engine ./src/...

# Final stage
FROM alpine:3.24
RUN apk update && apk upgrade --no-cache
WORKDIR /app
COPY --from=builder /app/assessment-engine .
EXPOSE 9103
CMD ["/app/assessment-engine"]
