# Local development

## Dependencies

1. https://www.rust-lang.org/
2. `sudo apt install libssl-dev openssl pkg-config cmake flex bison build-essential libz-dev libreadline-dev libclang-dev libopenblas-dev libpython3.10-dev python3-virtualenv`

## Installation

```
git submodule update --init --recursive
cd pgml-extension/
cargo install cargo-pgrx --version 0.7.4
cargo pgrx init
echo "shared_preload_libraries = 'pgml'" > ~/.pgrx/data-15/postgresql.conf
cargo pgrx run
```

