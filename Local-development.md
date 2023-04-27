# Local development

## Dependencies

1. https://www.rust-lang.org/
2. `sudo apt install libssl-dev openssl pkg-config cmake flex bison build-essential libz-dev libreadline-dev`

## Installation

```
cd pgml-extension/
cargo install cargo-pgrx --version 0.7.4
cargo pgrx init
cargo pgrx run
```