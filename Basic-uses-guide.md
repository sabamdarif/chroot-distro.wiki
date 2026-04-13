## How to Install a Distro

There are two ways to install a distro:

1. **Web UI:**
   - Launch the Web UI, then click the download button next to any distro.
   - During installation, you will be prompted to create a user. It is recommended to create a user at this stage.
   - If you want to skip the user creation prompt, go to **Settings** → **Installation** section → check `Skip User Creation`.

2. **Using the Terminal:**
   - In the terminal, first run `su` to enter the superuser shell, then run `chroot-distro install DISTRO-NAME`.
   - To list all available distros, run `chroot-distro list`.
   - During installation, you will be prompted to create a user. It is recommended to create a user at this stage.
   - To pass a username and password during installation, run `chroot-distro install --adduser username password DISTRO-NAME`.
   - To skip user creation, run `SKIP_USERADD=1 chroot-distro install DISTRO-NAME`.

## How to Login into a Distro

1. **Web UI:**
   - Click the play button, which will copy the login command to your clipboard.
   - Launch Termux, run `su`, and paste the command.
   - The login command has several options available. To learn about them, refer to this section:
     - https://github.com/sabamdarif/chroot-distro#available-options-1
   - To enable any of these options in the Web UI, go to the **Distro Config** page, then select your distro.
   - Under **Login Settings**, enable the options you want to use.
   - There is also an option to choose which user you want to login as. Change it to the desired user.
   - From the **Home** page, click the copy button to copy the updated command with all selected options, then paste and run it.

2. **Using the Terminal:**
   - Launch Termux, run `su`, then run `chroot-distro login DISTRO-NAME`.
   - The login command has several options available. To learn about them, refer to this section:
     - https://github.com/sabamdarif/chroot-distro#available-options-1
   - To use any option, pass it like this: `chroot-distro login --OPTION DISTRO-NAME`. For example, to use `--shared-tmp`, run `chroot-distro login --shared-tmp DISTRO-NAME`.
   - To login as a specific user, use the `--user` flag. It is recommended to always use `--user` when logging into a user account. For example, if your username is `sabamdarif` and you have Debian installed, run `chroot-distro login --user sabamdarif debian`.

> [!IMPORTANT]
> You may need to install `sudo`. To do so, first login into the distro as root and install it.

## How to Remove a Distro

1. **Web UI:**
   - Inside the Web UI, click the remove button beside the distro you want to remove.

2. **Using the Terminal:**
   - Launch Termux, run `su`, then run `chroot-distro remove DISTRO-NAME`.

> [!TIP]
> If you don't want to run `su` each time and want to use the `chroot-distro` command directly from the terminal, follow the instructions here:
> https://github.com/sabamdarif/chroot-distro#termux-integration