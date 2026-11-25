# Network

[简体中文](https://github.com/yunshuangxiao/embrith/wiki/Network) | **English**

Entry: Settings > Network. The page has two groups: **Wireless** and **Network services**.

![Network settings](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/settings_network.png)

## Concept

Wi-Fi and Bluetooth belong to the Kindle. The network seen inside the Android container (eth0, called "Local network") is forwarded through the Kindle's Wi-Fi.

## Wi-Fi

1. Settings > Network > Wireless, turn Wi-Fi on.
2. Tap "Choose a Wi-Fi network". The list comes from the Kindle's latest scan; tap "Refresh" to scan again.
3. Tap a saved network to connect.

Notes:

- By default only networks already saved on the Kindle can be joined. Connect a new network once in the Kindle's own settings first.
- Or turn on "Allow entering Wi-Fi passwords": a security notice is shown first; after confirming, tap an unsaved encrypted network to enter its password. The password is 8 to 63 characters and must not contain quotes or backslashes. The password is written in plain text to a temporary file in the control directory (readable only by its owner, deleted right after the Kindle side reads it) ❓.
- Enterprise networks are not supported.
- Network information saved by the Kindle contains plain-text passwords; remove them before sending logs or screenshots.

## Bluetooth

Turn Bluetooth on and tap "Choose a Bluetooth device". Only paired devices are listed; tap to connect or disconnect. Pair new devices once in the Kindle's own settings first.

## DNS (Local network)

Settings > Network > Network services > Local network:

- Shows the container NIC state and address.
- DNS server presets: Automatic (default), Alibaba 223.5.5.5, Tencent 119.29.29.29, Google 8.8.8.8, Custom (1 to 3 IPv4 addresses, separated by spaces or commas).
- "No such NIC" means the Kindle side provides no network (bin/slirp4netns is missing).
- DNS settings have not been verified on the device ❓.

## SSH and SFTP

Entry: Settings > Network > Network services > SSH remote login. The built-in dropbear provides SSH and OpenSSH's sftp-server provides SFTP.

- Source and port: the Embrith and KOReader sources can run at the same time, but their ports must differ; a running one restarts automatically when its port changes. The Embrith source defaults to port 2222, user root.
- Login method:

| Source | Options |
|---|---|
| Embrith | Key file / Password (can be custom; empty means the Kindle root password) / No password |
| KOReader | Key file / System password (Kindle root) / No password |

- Key file: copy your computer's public key (for example id_ed25519.pub) to /mnt/us/.ssh/authorized_keys on the Kindle (or embrith/ssh/); for the KOReader source use /mnt/us/koreader/settings/SSH/authorized_keys. Without a public key file, switching warns that login will not be possible.
- A custom password needs at least 4 characters and is stored only as a hash.
- "No password": anyone on the same network can log in as root; use it only temporarily on your own network.
- The page shows the Kindle IP and the connect command. Turning off only stops listening; existing sessions stay. Inactive sessions can be cleaned up.
- Source priority: Embrith's built-in dropbear, KOReader, the Kindle's own. Custom password and no password only work with the built-in dropbear.
- Without starting Android: the SSH booklet in the Kindle library can also toggle SSH.

Connect examples:

```
ssh -p 2222 root@<Kindle-IP>
sftp -P 2222 root@<Kindle-IP>
```

If your computer reports REMOTE HOST IDENTIFICATION HAS CHANGED, run `ssh-keygen -R` for that address on the computer.

![SSH page](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/network_ssh.png)

## MTP (USB file transfer)

1. Connect the USB cable to the computer; Embrith shows the "USB connected" page.
2. The computer accesses Kindle storage over MTP and can transfer files.
3. When done, tap "Eject" (or just unplug) to resume.

Notes: while MTP is connected, Embrith cannot read Kindle data. Do not modify, move or delete anything in the system folder.

![MTP](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/en/usb_connected.png)

## Shortcuts

- Airplane mode, Wi-Fi, Bluetooth switches are in the control area of the pull-down panel (fixed boxes on the left: airplane mode, Wi-Fi, Bluetooth, invert).
- Gestures and quick buttons have a "Wi-Fi toggle" action; see [Home, settings and customization](https://github.com/yunshuangxiao/embrith/wiki/Home-and-Customization-EN).
