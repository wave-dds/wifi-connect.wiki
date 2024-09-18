* Built it on the raspberry pi3b
* Install rust toolchain (following official instructions) using `git@github.com:wave-dds/wifi-connect.git`
* clone repo
* Install cross for building for different architectures `cargo install cross`
* Install libdbus-1-dev
  * `sudo apt update`
  * `sudo apt install libdbus-1-dev`
* `cargo build --release` or `cross build --release --target aarch64-unknown-linux-gnu` to build for different architectures (available architectures are in Cross.toml)