# PortScout

A small, permission-conscious TCP port checker written in Rust. It checks a host you specify and reports which TCP ports accept connections. The default target is loopback; it does not scan the internet or attempt exploitation.

## Build
```sh
cargo build --release
```

## Usage
```sh
portscout [--host 127.0.0.1] [--ports 22,80,443] [--timeout-ms 300]
```
Use only against systems you own or are authorized to assess. PortScout performs ordinary TCP connection attempts and makes no claim about UDP services or process ownership.

## Exit codes
0 = scan completed; 2 = invalid arguments or scan setup error.
