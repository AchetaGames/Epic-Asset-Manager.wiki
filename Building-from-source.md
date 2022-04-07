### Build from source
 - Install rust using [rustup](https://rustup.rs/)
 - Install the stable toolchain
```bash
rustup install stable
rustup default stable
```
 - Install dependencies: **gtk4 libadwaita**
 - Clone the repository
```bash
git clone git@github.com:AchetaGames/Epic-Asset-Manager.git
```
 - Move into the repository
```bash
cd Epic-Asset-Manager
```
 - Configure the project
```bash
meson _build
```
 - Build the project (the resulting binary is in target/release/epic_asset_manager)
```bash
meson compile -C _build
```
 - Or install the project
```bash
meson install -C _build
```
