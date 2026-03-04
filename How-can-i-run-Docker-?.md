## Kernel Compatibility Check

Before attempting to run Docker/Flatpak, it is highly recommended to check if your kernel supports the necessary configurations.

### How to Check

1.  **Install Termux** (if not already).
2.  **Run the Compatibility Check Script**:

    The following script checks for kernel configurations required by Docker

> [!NOTE]
> This test was verified on **Realme RMX3085** with **Kernel 4.19.325 (Android 15 Custom ROM)**.

```bash
pkg install wget sudo

wget https://raw.githubusercontent.com/moby/moby/master/contrib/check-config.sh

chmod +x check-config.sh

sed -i '1s_.*_#!/data/data/com.termux/files/usr/bin/bash_' check-config.sh

sudo ./check-config.sh
```

### Expected Output

You should see output similar to this:

<div align="center">

![Compatibility Check](https://raw.githubusercontent.com/sabamdarif/chroot-distro/refs/heads/main/screeenshots/compatibility-check.png)

</div>

### How install and use it ?

Login into chroot-distro using the command:

> I am using debian as an example 

```bash
chroot-distro login --user USERNAME debian
```
```
sudo apt install docker.io
```

- Then logout and login back.
You must enable these services using serviced. 
  - Open the WebUI -> go to Settings -> and check Enable Serviced

- then login into chroot-distro again and run
```bash
sudo serviced enable dbus
```
- Then logout and login back.

- Just run docker to test it 

```
docker run hello-world
```
- you should see something like 

![Docker Running](https://raw.githubusercontent.com/sabamdarif/chroot-distro/refs/heads/main/screeenshots/docker.png) 

> [!TIP]
> For more details, check out this guide: [ivonblog](https://ivonblog.com/en-us/posts/sony-xperia-5-ii-docker-kernel/)