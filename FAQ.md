DebDroid allows you to run Debian applications in Termux, it does not require root access to work. This page covers what you can, what you should, what you should not do when using DebDroid.

# Where can I file a bug report?
For issues, submit new one in [issues page](https://github.com/zavocc/debdroid/issues/new)

# Is this affiliated to the Debian project?
No, the Debian project has no affiliation to this.

# The basics
## How to install DebDroid other than stable
It install stable by default as it is the common software version many people uses. If somehow you need to install other than stable, you can pass the `--suite` flag in the DebDroid script
```
debdroid install --suite [suite]
```

A list of suites can be listed with `debdroid install --list` argument.
WARNING: sid and testing constantly updates package versions in a way that their stability and usability won't be guaranteed! We recommend against trying to install these versions unless you are ready to face certain issues that I cannot provide solutions. For this one, if you have any issues when using such software, please identify the problem being presented first, whether if it's an upstream problem or caused by proot/Android restrictions that only occurs under `proot` environment.

Keep in mind that `old(old)stable` may be outdated and may present packages that is behind security and stability updates that Debian may not support anymore. Also use this with caution!

## How to install 32-bit version on Debian on 64-bit system (ARM64/x64)
Pass `--32` flag on `debdroid install` command, optionally you can also pass `--suite [suite]` as mentioned above to install other than stable. \
`debdroid install --32` or `debdroid install --32 --suite testing`

# Why another proot helper? There's already proot-distro and friends?
While [PRoot Distro](https://github.com/termux/proot-distro) is a good utility to deploy Linux distributions on Termux, however it only takes generic configuration for distributions to work and setup for the user to work on. DebDroid on the other hand tailors exclusively for Debian, using set of scripts to configure the Debian system. It was my personal script to run Debian with certain configuration, eventually this repository is published for use to everyone (as is!)

Compared to other PRoot helpers, DebDroid creates a user account with sudo access by default, enables all PRoot flags for programs compatibility (except QEMU), and sets necessary environment for programs to work. Many programs works out-of-the box, such as OpenSSH, PulseAudio and more.

You can use alternatives if you wish, no hard feelings :) Just a way to install Debian

# Why Debian? There's Ubuntu, Fedora, Arch and other good distros
Those are good but it has its own problems. Recent versions of Ubuntu focus more on snaps development current and in the future where snaps became the packaging ecosystem, in which snaps never work under proot due to the dependency of `systemd` and mounting squashfs to isolate the app's runtime files WHICH REQUIRES ROOT, making package installs like Chromium less straightforward with deb package format and [mixing Debian and Ubuntu repos](https://github.com/AndronixApp/AndronixOrigin/blob/dc67784511a166b503f75630d71af3fd4c7a5a79/Uninstall/ubchromiumfix.sh#L9) are [never a good practice in the first place!](https://wiki.debian.org/DontBreakDebian#Don.27t_make_a_FrankenDebian). 

Arch is bleeding edge and has no specific release versions apart from its date published release, if Arch pushes an update to specific package, there are slight chances that the package fails to run under `proot` in the future and there will be lesser chance for that package to be downgraded again to its last working one.

Debian on the other hand freezes packages to its associated version of Debian to its span of its support lifecycle for 5 years, expecting packages to work under proot with that version associated with the Debian release, with old packages from the repository pool and snapshot.debian.org being archived for usability and stability under proot in case one package fails a workaround can be used. The tradebacks of freezing packages that would work or expected to work for at least 5 years is outdated packages. However, that's the [Debian's goal](https://wiki.debian.org/DontBreakDebian#Don.27t_suffer_from_Shiny_New_Stuff_Syndrome) and Debian do provide updates and backports to its packages to ensure they are up to date for stability. Remember that NEW doesn't always mean better unless you are willing to figure out how to fix problems in a very constant manner.

# Can I use Web Browsers?
- For Firefox, it works out of the box. No additional configuration needed (as of Debian bookworm `firefox-esr`)
- For Chromium and derivatives, you must pass `--no-sandbox` flag to your launch script/command or in the desktop `Exec=` entry in `/usr/share/applications/chromium.desktop`

# Does sounds work?
Yes! However you must have PulseAudio server running first before the sounds being initiated.

Two methods of starting PulseAudio:
- XSDL: Just open XSDL and run it in the background, DebDroid will automatically route sounds to XSDL app (Note: there are slight latencies when using this)

- Termux: You must run two commands:
```
pulseaudio --start --exit-idle-time=-1 &&
pacmd load-module module-native-protocol-tcp auth-ip-acl=127.0.0.1 auth-anonymous=1
```

# How to run a OpenSSH or a Web server
PRoot sums ports lower than 1024 to 2000. For example, running an SSH server with port `22` will open and redirect to a port `2022` for outside unprivileged connectivity, while the port `22` remains open in the proot guest only.

If you run a server like OpenSSH server with its default configuration, it works out of the box (with your user account password)
```
sudo apt install openssh-server
sudo service ssh start

# On client device
ssh -p 2022 username@ip
```

The same thing for apache2 with its default configuration
```
sudo apt install apache2
sudo service apache2 start
termux-open http://localhost:2080
```

# Can I run Termux commands?
Yes! By default, Termux binaries are exposed to `proot` so you can run existing Termux native tools in Debian.

You can disable this anytime by running:
```
echo 0 > /.proot.debdroid/binfmt/corrosive-session
```

# Can I install DebDroid on external SD card or USB storage
No, as such access is very restricted for native Linux binaries (which is housed by Termux) not being able to directly utilize the Android storage framework without root for reading/writing files in a direct manner for `proot` to chroot into. Along with only FAT-based storage being supported which Linux cannot be installed on!

This would also require root, so your device must at least have 5gb of space available for most packages for you to install!

You can however optimize your storage usage by installing the packages you only need, reduce duplicates by only installing packages that isn't available on Termux, and use `sudo apt install [package] --no-install-recommends` to install the core packages.

Running `sudo apt clean` also removes downloaded deb cache

You can also use `apt autoremove` instead of `apt remove` to remove packages you don't need including it's orphaned package. (You can also combine it with `--purge` argument to clear configuration files too IF YOU NEED TO and the size difference would be lower with or without this)

# What are the things that doesn't work
This is generally a PRoot restriction running as unprivileged user (where most users use) on Android, because of the limitations, here are the things that you won't be able to do:
- Mounting devices (including FUSE)
- Direct access to hardware (no burning CD-ROMs, access to WiFi drivers)
- Things that requires systemd won't work (this includes snaps)
- RW access to restricted filesystems (/dev, /proc, /sys, and other read only Android filesystems)
- You cannot root your phone with this
- Running containers like docker doesn't works

# English is not my native language
DebDroid configuration step during install or manually invoked `sudo dpkg-reconfigure locales` lets you choose languages. Note that not all languages can be applied to english-only written software. DebDroid script itself is English written as well!

# For developers
## The debdroid script coding styles doesn't look good
Even if DebDroid script works okay but the script structure doesn't look good (to you). Remember that as long it works, it works. I try to make the code maintainable and workable as possible, but sometimes things may be overlooked that might possibly do harm than good. You can create a pull request that would help me and others about your change but remember that your change must also include how X works or why is X is better than the previous Y, and how does it benefit for everyone and not just you understanding the code.

DebDroid splits scripts to their own respective purpose:
- The main `debdroid.sh` script
- The `debian_config.sh` script to configure Debian to be run on DebDroid, this is invoked either `debdroid reconfigure` and mainly during second-stage phase in `install` argument
- `run_debian.sh` is the source-able script for `launch` argument
- `mountpoints.sh` is the mountpoints configuration for `run_debian.sh` for you to expose files in the Debian system