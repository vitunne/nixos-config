#### do the magic

Local commands (run from the repository root):

```sh
# Apple Silicon macOS
nix run .#build -- --show-trace
sudo nix run .#build-switch
sudo nix run .#rollback

# x86_64 NixOS / WSL
nix run .#build-switch
```

App wrappers are provided for `aarch64-darwin` and `x86_64-linux` only.
The other architectures still have configuration outputs for direct rebuilds.
This is a personal configuration: edit user settings in `flake.nix`, `hosts/`
and `modules/` directly. The template `apply`, key-management and `install`
commands are not provided.

##### nix-wsl
```
sudo nixos-rebuild switch --flake github:vitunne/nixos-config/personal#x86_64-linux
```

##### mac
```
# install deps
xcode-select --install

# select no to install upstream nix
curl --proto '=https' --tlsv1.2 -sSf -L https://install.determinate.systems/nix | sh -s -- install

# build nix darwin
nix build nix-darwin

# run flake
sudo ./result/bin/darwin-rebuild switch --flake "github:vitunne/nixos-config/personal#aarch64-darwin" && sudo rm /result/bin/darwin-rebuild
```
