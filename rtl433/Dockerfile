FROM --platform=$BUILDPLATFORM ghcr.io/home-assistant/base:3.24

# Install build dependencies
RUN apk add --no-cache git cmake make gcc musl-dev librtlsdr-dev openssl-dev

# Clone and build rtl_433 with Nice Flor-s fix
RUN git clone https://github.com/merbanan/rtl_433.git /build && \
    cd /build && \
    git checkout 5975dc4f && \
    cmake -B build -DCMAKE_BUILD_TYPE=Release && \
    cmake --build build -j$(nproc) && \
    cp build/src/rtl_433 /usr/local/bin/rtl_433 && \
    rm -rf /build

# Install runtime dependencies
RUN apk add --no-cache librtlsdr openssl

# Copy service definition
COPY rootfs/ /

ENTRYPOINT ["/init"]
