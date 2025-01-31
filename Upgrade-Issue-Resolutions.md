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
