FROM alpine:3.22
ARG TARGETARCH
COPY ${TARGETARCH}/benchmark-runner /usr/local/bin/benchmark-runner
ENTRYPOINT ["/usr/local/bin/benchmark-runner"]
