## Build Live Installer
- `nix build --experimental-features 'nix-command flakes' .#nixosConfigurations.live-usb.config.system.build.isoImage --impure`

## Installation

1. Partition Disk

```bash
sudo parted /dev/sda
mklabel gpt
mkpart ESP fat32 1MiB 513MiB
mkpart primary 513MiB 100%
quit
```

2. Format Partitions

```bash
mkfs.fat -F32 /dev/sda1
mkfs.ext4 /dev/sda2
```

3. Mount Filesystems

```bash
sudo mount /dev/sda2 /mnt
mkdir -p /mnt/boot
sudo mount /dev/sda1 /mnt/boot
```

4. Copy SSH Credentials

```bash
sudo cp -r /iso/etc/nixos/dotfile/ /etc/nixos/
sudo chmod 600 /etc/nixos/dotfile/.cred/user/live/ssh/*
```

5. Start SSH Agent and Generate NixOS Config

```bash
eval "$(ssh-agent -s)"
sudo nixos-generate-config --root /mnt
```

6. Clone passwd into /mnt/etc/nixos/ 

```bash
sudo git clone git@github.com:mr360/passwd.git
```

7. Install NixOS 

```bash
sudo nixos-install
```


## First Use Setup
A few manual steps are needed to complete the NixOS setup. Not all actions are required rather they depend on the machine.

- Setup Syncthing Folders (Client Server Model)
- Setup Libvirt & GPU Passthrough (Dual GPU Required)
- Setup Docker Containers (Server Only)
  - Nextcloud Setup 
  - Bind9 Setup 
  - Code Setup 
  - Jellyfin Setup 

## Server Setup 

```
[foxskis@storage-r710:~/nix-config]$ journalctl -u docker-coder.service --follow
[foxskis@storage-r710:~/nix-config]$ sudo systemctl restart docker-coder.service
[foxskis@storage-r710:~/nix-config]$ docker container exec -it coder-postgresdb bash
root@d93a72511133:/# sh bootstrap/bootstrap.sh
INSERT 0 1
INSERT 0 1
root@d93a72511133:/# exit
exit

[foxskis@storage-r710:~/nix-config]$ docker container exec -it jellyfin bash
root@25e27e8de0a8:/# sh installer/install.sh
....
exit

[foxskis@storage-r710:~/nix-config]$ docker container exec -it nextcloud bash
root@13e268b2f625:/# sh installer/installer.sh
⏳ Waiting for database (nextcloud-mariadb:3306)...
✅ Database is reachable
🚀 Installing Nextcloud...
...
exit

```



## Notice
- Review `remote.*.home` in NixOS config if the hostname is changed in bind9 `.zone` file. 
- Review `programs.git` `userName` and `userEmail`
- Review & append `syncthingtray.ini` connections 
- Prefer to configure server first and then client machines