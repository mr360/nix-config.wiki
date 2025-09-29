# 23.11 
### Syncthing 

- **Issue 1:** Syncthing services will not startup due the service trying to create the `.config/syncthing` folder within `/var/lib/`
    - **Temp Resolution:** `sudo ln -s /home/<user>/.config/syncthing /var/lib/syncthing`
    - **Resolution:**  [dataDir = "/home/${config.builderOptions.user.name}";](https://github.com/NixOS/nixpkgs/blob/nixos-23.11/nixos/modules/services/networking/syncthing.nix#L537)
- **Issue 2:** SyncthingTray will not sync because the API key doesn't match after Syncthing update.
    - **Resolution:**  The `synthingtray.ini` `apiKey` needs to be updated to match the Syncthing GUI apiKey value stored in  `.config/syncthing/config.xml`

# 24.05

- No issues to report

# 24.11

- Terminal backspace doesn't work -- might be an issue with TMux as backspace is nominal in other applications
    - **Resolution:** Backspace maps to `C-h` and `C-h` was being mapped to moving between TMux panes. [commit/879970a](https://github.com/mr360/nix-config/commit/879970a0f2ea27a51ab066de71426432b271cd5a)

# 25.05
- Upgrade devcontainer-cli node version to 20 as 18 is depreciated 
- Add `security.pam.services.xscreensaver.enable = true;` to resolve password initiation failure for xscreensaver.
