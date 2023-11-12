## Build Live Installer
- TODO

## Installation
- TODO

## First Use Setup
A few manual steps are needed to complete the NixOS setup. Not all actions are required rather they depend on the machine.

- Setup Syncthing Folders (Client Server Model)
- Setup Libvirt & GPU Passthrough (Dual GPU Required)
- Setup Docker Containers (Server Only)
  - Nextcloud Setup 
  - Bind9 Setup 
  - Code Setup 
  - Jellyfin Setup 

## Notice
- Review `remote.*.home` in NixOS config if the hostname is changed in bind9 `.zone` file. 
- Review `programs.git` `userName` and `userEmail`
- Review & append `syncthingtray.ini` connections 
- Prefer to configure server first and then client machines