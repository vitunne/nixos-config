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
```sh
# install Xcode Command Line Tools
xcode-select --install

# install Lix (open a new shell after installation)
curl -sSf -L https://install.lix.systems/lix | sh -s -- install

# back up files managed by nix-darwin if present (Lix installer creates them)
for f in /etc/nix/nix.conf /etc/bashrc /etc/zshrc; do
  [ -f "$f" ] && [ ! -L "$f" ] && sudo mv "$f" "$f.before-nix-darwin"
done

# bootstrap nix-darwin and apply the flake
sudo nix --extra-experimental-features 'nix-command flakes' run github:LnL7/nix-darwin/master#darwin-rebuild -- switch --flake "github:vitunne/nixos-config/personal#aarch64-darwin"
```

If migrating from Determinate Nix on an existing Mac, uninstall it first with `/nix/nix-installer uninstall`, then follow the steps above.
