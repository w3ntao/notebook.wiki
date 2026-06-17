## font
### fixed width
* [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
* [Fantasque Sans Mono](https://github.com/belluzj/fantasque-sans)
* [Iosevka, IosevkaTermSlab](https://www.nerdfonts.com/font-downloads)
* [Input Mono](https://input.djr.com)
* [Intel One Mono](https://github.com/intel/intel-one-mono)
* [Nerd Fonts](https://www.nerdfonts.com/font-downloads)
* [Fira Code](https://github.com/tonsky/FiraCode)
* [Cascadia Code](https://github.com/microsoft/cascadia-code)
* [PT Code](https://github.com/w3ntao/PTCode) (PT Mono with Ligature)
* [Inconsolata](https://fonts.google.com/specimen/Inconsolata)
* [Consolas](https://www.dafontfree.io/consolas-font/)

### non fixed width
* [Titillium Web](https://fonts.google.com/specimen/Titillium+Web)
* [Linux Libertine](https://www.dafont.com/linux-libertine.font)
* [Linux Biolinum](https://www.dafont.com/linux-biolinum.font)

### install fonts
[w3ntao/fonts](https://github.com/w3ntao/fonts)
```
$ curl https://raw.githubusercontent.com/w3ntao/fonts/refs/heads/master/install.sh | bash
```


## color theme
* Monokai Unified, Monokai++ (for VS-Code)
* `Monokai Class` and `Monokai Pro (Filter Spectrum)` from [Monokai Pro](https://plugins.jetbrains.com/plugin/13643-monokai-pro-theme) (for JetBrains)
* [MonokaiVibrant](https://marketplace.visualstudio.com/items?itemName=s3gf4ult.monokai-vibrant) (for Visual Studio IDE)

## plugin
* rainbow brackets (for VS-Code and JetBrains)
* indent rainbow (For VS-Code)

## shell
* fish - Oh My Fish
* [oh-my-fish](https://github.com/oh-my-fish/oh-my-fish) theme: 
  * [omega](https://github.com/w3ntao/omega)
  * [one-clearance](https://github.com/w3ntao/one-clearance)
  * lambda
  * clearance

install OMF and themes:
```
$ curl https://raw.githubusercontent.com/oh-my-fish/oh-my-fish/master/bin/install | fish
$ curl https://raw.githubusercontent.com/w3ntao/install-omf-theme/refs/heads/main/install.sh | bash
$ omf theme omega
```

## terminal
* [Hyper](https://hyper.is/)
* Windows Terminal
* [Warp](https://www.warp.dev/)

## basic config
```
$ sudo apt install fish vim tig wget curl locate tmux cmake silversearcher-ag build-essential mpv fonts-deva-extra python-is-python3 chromium libfuse2
$ sudo apt download

$ git config --global core.editor "vim"; \
  git config --global alias.hist \
"log --pretty=format:'%C(yellow)[%ad]%C(reset) %C(green)[%h]%C(reset) | %s %C(bold cyan)[%an]%C(reset) %C(blue)%d%C(reset)' --graph --date=short"

$ git config --global user.name "Wentao Liu"; \
  git config --global user.email "wentao.liu.zero@outlook.com"; \
  git config --global core.filemode false;
```

## Debian/Ubuntu /etc/environment
```
$ cat /etc/environment

PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/local/cuda/bin:/usr/games:/usr/local/games:/snap/bin:~/.npm-global/bin"

CUDACXX=/usr/local/cuda/bin/nvcc

GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx

$ fish_add_path /usr/local/cuda/bin
```

## install CUDA

always update `linux-headers` before installing driver:
```
$ sudo apt install linux-headers-$(uname -r)
```

follow https://developer.nvidia.com/cuda-downloads?target_os=Linux

```
# install cuda-keyring
$ sudo apt-get install cuda-toolkit-13-3 cuda-drivers
```

## uninstall CUDA
```
$ sudo apt-get install -f -o Dpkg::Options::="--force-overwrite"
$ sudo apt purge "*nvidia*" "*cuda*" "*cudnn*" --autoremove
```

## Debian change windows manager to x11 (to avoid FPS 30 lock)
### Ubuntu
https://askubuntu.com/questions/961304/how-do-you-switch-from-wayland-back-to-xorg-in-ubuntu-17-10

edit `/etc/gdm3/custom.conf` and uncomment the line:
```
#WaylandEnable=false
```
### Debian (gnome)
1. log out
2. select gear icon (bottom right)
3. select GNOME on Xorg


## pinyin 拼音
https://muzing.top/posts/3fc249cf
```
$ sudo apt install fcitx5 fcitx5-chinese-addons fonts-noto-cjk

# add the following to /etc/environment:
export XMODIFIERS=@im=fcitx
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
```

## Ubuntu update all firmware
```
$ sudo apt update \
    && sudo apt install fwupd \
    && fwupdmgr refresh --force \
    && fwupdmgr get-updates \
    && fwupdmgr update
```

https://askubuntu.com/questions/1394105/how-can-i-upgrade-my-device-firmware-from-the-command-line


## sync/backup
* dropbox

install dropbox:
`$ sudo apt install nautilus-dropbox`
and then install Dropbox Headless via command line
https://askubuntu.com/questions/154671/dropbox-install-stuck-at-99-how-do-i-fix-it-and-any-dpkg-errors

## Gnome:
install GNOME extension gTile
https://extensions.gnome.org/extension/28/gtile

How to prevent Gnome-shell's Alt+Tab from grouping windows from similar apps?
https://superuser.com/questions/394376/how-to-prevent-gnome-shells-alttab-from-grouping-windows-from-similar-apps

bring back dropbox icon tray:
Disable GNOME Extension TopIcons Plus and instead install and enable gnome-shell-extension-appindicator, reboot, done.
https://github.com/ubuntu/gnome-shell-extension-appindicator