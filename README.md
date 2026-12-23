# maketnu

Build your own bootable distribution from [FreeTNU](https://github.com/tnuproject/freetnu),
on FreeTNU. One POSIX shell script and a directory that describes the result.

![A distribution made with maketnu, at its login prompt](docs/boot.png)

## Quick start

On any FreeTNU system, the minimal live ISO included:

```sh
sudo tpkg install maketnu
maketnu init mine            # a copy of the "minimal" example
$EDITOR mine/profile.conf mine/packages
sudo maketnu build mine      # -> out/mytnu-1.0-x86_64.iso
```

The image starts from a DVD or a USB stick, with BIOS or UEFI firmware:

```sh
sudo dd if=out/mytnu-1.0-x86_64.iso of=/dev/sdX bs=4M
```

Without the package: clone this repository and run `./maketnu` from it.

Space: the minimal edition with a few packages needs about 600 MB of work space
and took half a minute in a virtual machine. The live system keeps files in
memory, so for a desktop use an installed system or give `-w` a real disk.

## A profile

| File | What it is |
| --- | --- |
| `profile.conf` | names, base edition, accounts, language, keyboards, services: `KEY = VALUE` |
| `packages` | one package a line; `-name` removes one of the base |
| `overlay/` | copied over the root of the new system; files belong to root |
| `permissions` | `path owner:group mode`, for files that need something else |
| `customize.sh` | run as root inside the new system, last |
| `limine.conf` | the boot menu, instead of the generated one (`@TITLE@`, `@CMDLINE@` are replaced) |

Only `profile.conf` is required. `maketnu check DIRECTORY` finds mistakes in all
of them without building anything.

### profile.conf

| Key | Default | |
| --- | --- | --- |
| `name`, `version` | none | name of the ISO and `ID` in os-release |
| `title`, `codename`, `variant`, `homepage` | | what people see |
| `base` | `minimal` | `minimal`, `server` or `kde-desktop` |
| `base_version` | `latest` | a release of FreeTNU, such as `0.5.0` |
| `hostname`, `timezone`, `locale` | as the base | |
| `keymaps` | `us` | one entry of the boot menu each |
| `cmdline`, `timeout` | | for the kernel, and the menu's seconds |
| `user`, `user_password`, `root_password` | `liveuser`, none, FreeTNU's | accounts of the live system |
| `services_on`, `services_off` | | for `bootctl enable` and `disable` |
| `compress` | `auto` | `gzip`, `none`; `auto` compresses above 512 MiB |
| `updates` | `none` | `none`, `freetnu` or the address of your own update server |

Passwords in a profile are readable by whoever gets the profile. They are for the
live system: the installer asks for new accounts.

### Examples

`maketnu profiles` lists them; `maketnu init DIR -p NAME` copies one.

- **minimal**: text console, htop and tmux
- **i3**: the i3 window manager with a login screen
- **kde**: the KDE Plasma edition with its graphical installer

## How it works

1. The ISO of the base edition is downloaded and checked against the release's SHA-256
   (or taken from `-b FILE`).
2. Its root file system is unpacked. `tpkg` runs inside it (`chroot`) to
   remove and install packages; signatures are checked as on any system.
3. Names, accounts and settings are applied, then `overlay/`, `customize.sh` and
   `permissions`.
4. The tree is packed again, the kernel and its drivers stay the ones of the base
   (they belong together), and `xorriso` writes a hybrid image that `limine` boots.

The FreeTNU installer in the image installs what the image holds.

## Your own packages

`tpkg build DIR` makes a `.tpkg`. Serve a repository (see `tpkg(8)`) and build with
`-r 'repo mine https://example.org/repo stable'`, or put a file in `overlay/` and
install it from `customize.sh` with `tpkg install -y /path/file.tpkg`.

## Name and licence

maketnu is under the BSD 2-Clause licence. What an image contains has the licences of
its parts; publish their sources where they ask for it. Give a changed system a name
other than FreeTNU.
