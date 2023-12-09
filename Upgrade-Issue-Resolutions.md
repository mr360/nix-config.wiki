# 23.11 
### Syncthing 

- **Issue 1:** Syncthing services will not startup due the service trying to create the `.config/syncthing` folder within `/var/lib/`
    - **Resolution:** `sudo ln -s /home/<user>/.config/syncthing /var/lib/syncthing`
- **Issue 2:** SyncthingTray will not sync because the API key doesn't match after Syncthing update.
    - **Resolution:**  The `synthingtray.ini` `apiKey` needs to be updated to match the Syncthing GUI apiKey value stored in  `.config/syncthing/config.xml`


