## Some Issues and Their Fixes to Get Flatpak Running Under chroot-distro 

# How to Install Flatpak?

#### Login into chroot-distro using the command:

> I will be using Debian as an example 

```bash
chroot-distro login debian
```
- To install Flatpak Run 
```bash
sudo apt install flatpak
```

#### When you install Flatpak for the first time you must logout and login back once, and when you do that you might see a message saying `Warning: bwrap (Flatpak) does not have setuid bit set.` which is OK.
#### Then add Flathub using this command:
```bash
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```
Then logout and login back.

#### You must enable these services using `serviced`. Run:

- Open the WebUI -> go to Settings -> and check `Enable Serviced`

```bash
sudo serviced enable dbus 
```
```bash
sudo serviced enable polkit
```
```bash
sudo serviced enable flatpak-system-helper
```

# I can't install programs when I am on a normal user!
OR
## FIX:- Warning: Failed to get revokefs-fuse socket from system-helper: Flatpak system operation GetRevokefsFd not allowed for user

#### Run these commands to fix the issue:
##### Set polkit rule to bypass authentication:
```bash
sudo mkdir -p /etc/polkit-1/rules.d
```

```bash
sudo tee /etc/polkit-1/rules.d/49-flatpak.rules << 'EOF'
polkit.addRule(function(action, subject) {
    if (action.id.indexOf("org.freedesktop.Flatpak.") == 0) {
        if (subject.isInGroup("sudo") || subject.isInGroup("wheel") || subject.isInGroup("adm")) {
            return polkit.Result.YES;
        }
    }
});
EOF
```

#### Check if fuse exists or not:
- Run this:
```bash
ls -la /dev/fuse
```
- If it looks like this:
```
crw-------. 1 root root 10, 229 Mar  3 13:29 /dev/fuse
```
- Then run this so normal users can open it:
```bash
sudo chmod 666 /dev/fuse
```
- Make /dev/fuse persist across reboots:
```bash
sudo tee /etc/udev/rules.d/99-fuse.rules << 'EOF'
KERNEL=="fuse", MODE="0666"
EOF
```
##### If not, then try installing fuse:
```bash
sudo apt install fuse3
```
##### Fix fusermount permissions:
```bash
sudo chmod u+s $(which fusermount3 2>/dev/null || which fusermount)
```
##### Make sure your user can use FUSE:
```bash
sudo groupadd -f fuse
```
```bash
sudo usermod -aG fuse $(whoami)
```
#### To check if fuse is working, run this:
```bash
python3 -c "
import os
fd = os.open('/dev/fuse', os.O_RDWR)
print('FUSE device opened successfully, fd=%d' % fd)
os.close(fd)
"
```
- It should print:
```
FUSE device opened successfully, fd=3
```