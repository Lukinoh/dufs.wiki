- You must install `musl-gcc` on your machine
- Build the project with a specific target: `cargo build --release --target=x86_64-unknown-linux-musl`
- Remove `target` from .dockerignore
- Edit the Dockerfile

```
FROM scratch
COPY ./target/x86_64-unknown-linux-musl/release/dufs /bin/dufs
STOPSIGNAL SIGINT
EXPOSE 5000
ENTRYPOINT ["/bin/dufs"]
```