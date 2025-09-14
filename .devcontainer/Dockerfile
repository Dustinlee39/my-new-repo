FROM rust:1.76-buster
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get update && apt-get install -y nodejs git build-essential curl \
    && rustup target add wasm32-unknown-unknown \
    && cargo install wasm-pack
WORKDIR /workspace
